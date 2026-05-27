# Modbus 485 通讯稳定性完整指南

## 目录
1. [通讯架构分析](#通讯架构分析)
2. [稳定性设计要点](#稳定性设计要点)
3. [您代码的优势分析](#您代码的优势分析)
4. [存在的潜在问题](#存在的潜在问题)
5. [优化建议](#优化建议)
6. [通讯验证机制](#通讯验证机制)
7. [故障诊断与恢复](#故障诊断与恢复)
8. [最佳实践](#最佳实践)

---

## 通讯架构分析

### 您的通讯模型

```
┌─────────────────────────────────────────┐
│          y1AxisFc (主控制函数)           │
├─────────────────────────────────────────┤
│ 1. 参数换算 (参数转换)                  │
│ 2. 控制字生成 (命令生成)                │
│ 3. 请求规划 (智能调度)    ← 核心       │
│ 4. 通讯执行 (发送接收)                  │
│ 5. 结果处理 (状态更新)                  │
│ 6. 状态回写 (HMI 显示)                  │
└─────────────────────────────────────────┘
       ↓              ↓              ↓
┌──────────────┬────────────────┬──────────────┐
│y1AxisSend.fc │y1AxisDb.db    │y1ModbusCommFc│
│(外部写入)    │(数据结构)      │(485端口)     │
└──────────────┴────────────────┴──────────────┘
```

### 通讯流程解析

```
扫描周期循环：

第 N 周期                    第 N+1 周期
├─────────────────┤ ├──────────────────┤
│ 请求规划        │ │ 通讯执行         │
│ 决定本周期      │ │ MB_MASTER 发送   │
│ 是否发送、      │ │ 从站响应         │
│ 发送什么       │ │ 返回结果         │
│                 │ │                  │
│ urgentRequest   │ │ masterDone ✓     │
│ pollPulse       │ │ masterError ✗    │
│ pending...      │ │ masterBusy ⏳     │
└─────────────────┘ └──────────────────┘
        ↓                      ↓
    设置标志               获取结果
    requestPlanState        保存数据
```

---

## 稳定性设计要点

### 1. 避免消息轰炸（Message Storm）

您的实现中的优秀设计：

```scl
// ✓ 好的做法：10Hz 轮询频率控制
"y1AxisDb".pollPulse := "Clock_10Hz" AND NOT "y1AxisDb".pollClockMemory;

// ✓ 好的做法：三层优先级
"y1AxisDb".urgentRequest := 
    "y1AxisDb".faultResetCmd              // 优先级最高：故障复位
    OR "y1AxisDb".commandWord <> ...      // 优先级中：命令变化
    OR "commonDbHmi".h_x_y1SetFrequencyBtn // 优先级中：频率设置
    OR "y1AxisDb".directionChangePending   // 优先级中：方向变化
    OR ...;                                // 优先级低：定期轮询
```

**关键概念：** 不能频繁发送相同的命令

```scl
// ✗ 错误：每周期都发送
IF bRunning THEN
    SendCommand(running);  // 每个周期都发一遍，造成轰炸
END_IF;

// ✓ 正确：变化时发送
IF bRunning AND NOT bRunningMemory THEN
    SendCommand(running);  // 只在变化时发送一次
END_IF;
bRunningMemory := bRunning;
```

### 2. 通讯状态机管理

您的设计采用分步轮询：

```scl
CASE "y1AxisDb".step OF
    y1Step_writeFrequency:    // 写频率（1000H）
    y1Step_writeCommand:      // 写命令（2000H）
    y1Step_readFrequency:     // 读频率（1001H）
    y1Step_readStatus:        // 读状态（3000H）
    y1Step_readFault:         // 读故障（8000H）
END_CASE;
```

**优势：**
- 避免一次发送过多数据导致超时
- 循环读取各个寄存器，分散通讯压力
- 故障代码单独读取，不阻塞正常通讯

### 3. 方向切换的特殊处理

```scl
// ✓ 正确：方向切换时强制优先发送控制命令
IF "y1AxisDb".directionChangePending
    OR "y1AxisDb".commandWord <> "y1AxisDb".lastCommandWord THEN
    "y1AxisDb".step := y1Step_writeCommand;
END_IF;

// ✓ 正确：频率变化检测
IF "y1AxisDb".setFrequencyRaw <> "y1AxisDb".lastSetFrequencyRaw THEN
    "y1AxisDb".forceCommandAfterFrequency := true;
END_IF;
```

**重要原理：** 频率和方向独立控制
- 先写频率（1000H）
- 再写方向命令（2000H）
- 两者分开发送，避免冲突

---

## 您代码的优势分析

### ✓ 优秀的设计模式

#### 1. **请求规划机制**（Request Planning）

```scl
"y1AxisDb".requestPlanState := 
    1;  // 未就绪
    2;  // MB_MASTER 忙
    3;  // REQ 占用
    4;  // 无请求
    10; // 准备发送
    20; // 外部写
    21; // 写控制字
    22; // 写频率
```

**优点：** 通过诊断字段可以完全看清通讯阻塞原因

#### 2. **变化检测机制**

```scl
// 记录上次的值
"y1AxisDb".lastCommandWord := "y1AxisDb".commandWord;
"y1AxisDb".lastSetFrequencyRaw := "y1AxisDb".setFrequencyRaw;

// 对比检测变化
IF "y1AxisDb".commandWord <> "y1AxisDb".lastCommandWord THEN
    // 发送
END_IF;
```

**优点：** 只有变化时才发送，大大减少通讯量

#### 3. **外部写队列机制**

```scl
IF NOT "y1AxisDb".pendingWriteRequest THEN
    // 接受新请求
    "y1AxisDb".pendingWriteRequest := true;
ELSE
    // 请求队列忙
    "y1AxisDb".pendingWriteBusy := true;
END_IF;
```

**优点：** 单串口单请求，不会丢命令

#### 4. **错误分类处理**

```scl
IF "y1AxisDb".loadError THEN
    // Modbus 初始化失败
    "y1AxisDb".axisParams.o_i轴功能块错误源 := 9;
ELSIF "y1AxisDb".masterError THEN
    // 通讯故障
    "y1AxisDb".axisParams.o_i轴功能块错误源 := 10;
END_IF;
```

**优点：** 可区分初始化错误和通讯错误

---

## 存在的潜在问题

### ⚠️ 问题 1：缺乏通讯超时保护

```scl
// 当前代码
"MB_MASTER_DB"(REQ := "y1AxisDb".masterReq,
               ...
               BUSY => "y1AxisDb".masterBusy,
               ERROR => "y1AxisDb".masterError,
               STATUS => "y1AxisDb".masterStatus);
```

**风险：** 如果从站无响应，`masterBusy` 一直为 TRUE，导致通讯卡死

### ⚠️ 问题 2：缺乏通讯恢复机制

```scl
// 当前代码中
IF NOT "y1AxisDb".commReady
    AND NOT "y1AxisDb".loadReq
    AND NOT "y1AxisDb".loadError THEN
    "y1AxisDb".loadReq := true;  // 仅一次补发
END_IF;
```

**风险：** 如果通讯断线，无法自动恢复

### ⚠️ 问题 3：缺乏读写配套检验

```scl
// 当前代码中只写不读验证
IF y1Step_writeFrequency THEN
    // 写入频率
    "y1AxisDb".lastSetFrequencyRaw := "y1AxisDb".setFrequencyRaw;
END_IF;

// 没有验证：写入的频率是否确实被变频器接受？
```

**风险：** 无法确认命令是否真的执行了

### ⚠️ 问题 4：缺乏通讯监控统计

```scl
// 当前代码中缺少
// - 通讯成功率统计
// - 平均响应时间
// - 最大响应时间
// - 错误频率统计
```

**风险：** 无法评估通讯健康度

### ⚠️ 问题 5：频率换算可能溢出

```scl
// 当前代码
#scaledValue := #i_f_targetFrequency / #i_f_maxFrequency * 10000.0;
IF #scaledValue > 10000.0 THEN
    #scaledValue := 10000.0;  // 简单截断
```

**风险：** 负值处理可能有问题

---

## 优化建议

### 优化 1：添加通讯超时保护

创建新文件 `y1CommWatchdog.fc`：

```scl
FUNCTION_BLOCK FB_CommWatchdog
VAR_INPUT
    bMasterBusy : BOOL;
    tTimeoutLimit : TIME := T#3000ms;  // 3秒超时
END_VAR

VAR_OUTPUT
    bTimeout : BOOL;
    iTimeoutCount : INT;
END_VAR

VAR
    tBusyStartTime : TIME;
    bBusyMemory : BOOL;
END_VAR

BEGIN
    (* 检测 BUSY 上升沿 *)
    IF bMasterBusy AND NOT bBusyMemory THEN
        tBusyStartTime := CURRENT_TIME;
    END_IF;
    bBusyMemory := bMasterBusy;
    
    (* 检查是否超时 *)
    IF bMasterBusy THEN
        IF (CURRENT_TIME - tBusyStartTime) > tTimeoutLimit THEN
            bTimeout := TRUE;
            iTimeoutCount := iTimeoutCount + 1;
        ELSE
            bTimeout := FALSE;
        END_IF;
    ELSE
        bTimeout := FALSE;
    END_IF;
    
END_FUNCTION_BLOCK
```

在 `y1AxisDb.db` 中添加：

```scl
VAR
    commWatchdog : FB_CommWatchdog;
    iCommTimeoutCount : INT := 0;      // 超时次数
    tLastCommTime : TIME;              // 最后通讯时间
    tCommResponseTime : TIME;          // 响应时间
END_VAR
```

在 `y1ModbusCommFc.fc` 中调用：

```scl
REGION 通讯超时保护
"y1AxisDb".commWatchdog(
    bMasterBusy := "y1AxisDb".masterBusy,
    tTimeoutLimit := T#3000ms
);

IF "y1AxisDb".commWatchdog.bTimeout THEN
    // 通讯超时，强制重新初始化
    "y1AxisDb".loadReq := true;
    "y1AxisDb".commReady := false;
    "y1AxisDb".iCommTimeoutCount := "y1AxisDb".iCommTimeoutCount + 1;
END_IF;
END_REGION
```

### 优化 2：自动恢复机制

修改 `y1ModbusCommFc.fc`：

```scl
REGION 端口初始化与自动恢复
VAR
    tLastCommRestoreTime : TIME;
    iConsecutiveErrors : INT := 0;
    tErrorRecoveryInterval : TIME := T#5000ms;  // 5秒尝试恢复
END_VAR

IF "FirstScan" THEN
    "y1AxisDb".commReady := false;
    "y1AxisDb".loadReq := true;
    tLastCommRestoreTime := CURRENT_TIME;
END_IF;

(* 故障复位或手动恢复 *)
IF "commonDbHmi".h_x_y1FaultResetBtn AND "y1AxisDb".loadError THEN
    "y1AxisDb".loadReq := true;
    "y1AxisDb".commReady := false;
    iConsecutiveErrors := 0;
END_IF;

(* 通讯就绪时重置错误计数 *)
IF "y1AxisDb".commReady THEN
    iConsecutiveErrors := 0;
END_IF;

(* 自动恢复：如果通讯未就绪且未在初始化中 *)
IF NOT "y1AxisDb".commReady
    AND NOT "y1AxisDb".loadReq
    AND NOT "y1AxisDb".loadError
    AND (CURRENT_TIME - tLastCommRestoreTime) >= tErrorRecoveryInterval THEN
    "y1AxisDb".loadReq := true;
    tLastCommRestoreTime := CURRENT_TIME;
END_IF;

(* 通讯错误时增加计数 *)
IF "y1AxisDb".masterError THEN
    iConsecutiveErrors := iConsecutiveErrors + 1;
    
    (* 连续 3 次错误则重新初始化 *)
    IF iConsecutiveErrors >= 3 THEN
        "y1AxisDb".loadReq := true;
        "y1AxisDb".commReady := false;
        iConsecutiveErrors := 0;
    END_IF;
END_IF;

MB_COMM_LOAD_DB(REQ := "y1AxisDb".loadReq,
                PORT := "Local~CB_1241_(RS485)",
                BAUD := "y1AxisDb".baud,
                PARITY := "y1AxisDb".parity,
                MB_DB := "MB_MASTER_DB",
                DONE => "y1AxisDb".loadDone,
                ERROR => "y1AxisDb".loadError,
                STATUS => "y1AxisDb".loadStatus);

IF "y1AxisDb".loadDone THEN
    "y1AxisDb".loadReq := false;
    "y1AxisDb".commReady := true;
    iConsecutiveErrors := 0;
ELSIF "y1AxisDb".loadError THEN
    "y1AxisDb".loadReq := false;
    "y1AxisDb".commReady := false;
END_IF;
END_REGION
```

### 优化 3：通讯验证与确认

创建新文件 `y1CommVerification.fc`：

```scl
FUNCTION_BLOCK FB_CommVerification
VAR_INPUT
    iWriteValue : INT;
    iReadValue : INT;
    bCheckEnabled : BOOL;
END_VAR

VAR_OUTPUT
    bVerifyPassed : BOOL;
    iVerifyFailCount : INT;
    iConsecutivePassCount : INT;
END_VAR

VAR
    iWriteValueMemory : INT;
    bWriteValueChanged : BOOL;
    iCheckDelay : INT;  // 延迟周期数，等待变频器更新
END_VAR

BEGIN
    bWriteValueChanged := iWriteValue <> iWriteValueMemory;
    
    IF bCheckEnabled AND NOT bWriteValueChanged THEN
        (* 写入值固定后，比对读取值 *)
        IF iReadValue = iWriteValue THEN
            bVerifyPassed := TRUE;
            iConsecutivePassCount := iConsecutivePassCount + 1;
        ELSE
            bVerifyPassed := FALSE;
            iVerifyFailCount := iVerifyFailCount + 1;
            iConsecutivePassCount := 0;
        END_IF;
    ELSE
        bVerifyPassed := FALSE;
        iCheckDelay := 0;
    END_IF;
    
    IF bWriteValueChanged THEN
        iWriteValueMemory := iWriteValue;
        iCheckDelay := 0;
    END_IF;
    
END_FUNCTION_BLOCK
```

### 优化 4：通讯监控统计

添加到 `y1AxisDb.db`：

```scl
VAR
    (* 通讯统计 *)
    iCommSuccessCount : INT := 0;      // 成功通讯次数
    iCommErrorCount : INT := 0;        // 通讯错误次数
    iCommSuccessRate : REAL := 100.0;  // 成功率 %
    tCommMinResponseTime : TIME := T#10000ms;  // 最小响应时间
    tCommMaxResponseTime : TIME := T#0ms;      // 最大响应时间
    tCommAvgResponseTime : TIME := T#0ms;      // 平均响应时间
    
    (* 通讯诊断 *)
    bCommHealthy : BOOL := FALSE;      // 通讯是否健康
    iCommHealthScore : INT := 0;       // 0-100，通讯健康分数
END_VAR
```

添加统计逻辑到 `y1AxisFc.fc` 的 "结果处理" 区域：

```scl
REGION 通讯统计更新
IF "y1AxisDb".masterDone OR "y1AxisDb".masterError THEN
    IF "y1AxisDb".masterError THEN
        "y1AxisDb".iCommErrorCount := "y1AxisDb".iCommErrorCount + 1;
    ELSE
        "y1AxisDb".iCommSuccessCount := "y1AxisDb".iCommSuccessCount + 1;
    END_IF;
    
    (* 计算成功率 *)
    IF ("y1AxisDb".iCommSuccessCount + "y1AxisDb".iCommErrorCount) > 0 THEN
        "y1AxisDb".iCommSuccessRate := 
            INT_TO_REAL("y1AxisDb".iCommSuccessCount) / 
            INT_TO_REAL("y1AxisDb".iCommSuccessCount + "y1AxisDb".iCommErrorCount) * 100.0;
    END_IF;
    
    (* 健康分数判断 *)
    IF "y1AxisDb".iCommSuccessRate >= 99.0 THEN
        "y1AxisDb".iCommHealthScore := 100;
        "y1AxisDb".bCommHealthy := TRUE;
    ELSIF "y1AxisDb".iCommSuccessRate >= 95.0 THEN
        "y1AxisDb".iCommHealthScore := 80;
        "y1AxisDb".bCommHealthy := TRUE;
    ELSIF "y1AxisDb".iCommSuccessRate >= 90.0 THEN
        "y1AxisDb".iCommHealthScore := 60;
        "y1AxisDb".bCommHealthy := FALSE;
    ELSE
        "y1AxisDb".iCommHealthScore := 0;
        "y1AxisDb".bCommHealthy := FALSE;
    END_IF;
    
    (* 重置计数器（防止溢出） *)
    IF ("y1AxisDb".iCommSuccessCount + "y1AxisDb".iCommErrorCount) >= 10000 THEN
        "y1AxisDb".iCommSuccessCount := 0;
        "y1AxisDb".iCommErrorCount := 0;
    END_IF;
END_IF;
END_REGION
```

### 优化 5：完善频率换算

修改 `y1Md200FrequencyFc.fc`：

```scl
REGION 频率换算（完善版）
(* 
频率转换规则：
1. 输入频率范围：-maxFrequency 到 +maxFrequency
2. Modbus 值范围：-10000 到 +10000（百分比）
3. 正值表示正向，负值表示反向
*)

IF #i_f_maxFrequency > 0.0 THEN
    (* 限制目标频率范围 *)
    #scaledValue := #i_f_targetFrequency / #i_f_maxFrequency * 10000.0;
    
    IF #scaledValue > 10000.0 THEN
        #scaledValue := 10000.0;
    ELSIF #scaledValue < -10000.0 THEN
        #scaledValue := -10000.0;
    END_IF;
    
    (* 转换为整数，四舍五入 *)
    IF #scaledValue >= 0.0 THEN
        #o_i_setFrequencyRaw := REAL_TO_INT(#scaledValue + 0.5);
    ELSE
        #o_i_setFrequencyRaw := REAL_TO_INT(#scaledValue - 0.5);
    END_IF;
    
    (* 读取频率换算回实际频率 *)
    #scaledValue := INT_TO_REAL(WORD_TO_INT(#i_w_currentRaw)) / 10000.0;
    
    (* 处理可能的负值 *)
    IF #scaledValue < 0.0 THEN
        #scaledValue := 0.0 - #scaledValue;
    END_IF;
    
    #o_f_currentFrequency := #scaledValue * #i_f_maxFrequency;
ELSE
    #o_i_setFrequencyRaw := 0;
    #o_f_currentFrequency := 0.0;
END_IF;
END_REGION
```

---

## 通讯验证机制

### 如何判断通讯成功？

```scl
FUNCTION_BLOCK FB_IsCommSuccess
VAR_INPUT
    bMasterDone : BOOL;
    bMasterError : BOOL;
    bMasterBusy : BOOL;
    tResponseTimeout : TIME := T#2000ms;
END_VAR

VAR_OUTPUT
    bSuccess : BOOL;
    bFailed : BOOL;
    bStillWaiting : BOOL;
END_VAR

VAR
    tRequestTime : TIME;
    bRequestMemory : BOOL;
END_VAR

BEGIN
    (* 通讯完成 = DONE 且 无错误 *)
    bSuccess := bMasterDone AND NOT bMasterError;
    
    (* 通讯失败 = 有错误标志 *)
    bFailed := bMasterError;
    
    (* 还在等待 = BUSY 或（超时未完成） *)
    bStillWaiting := bMasterBusy OR 
        (NOT bMasterDone AND NOT bMasterError AND 
         (CURRENT_TIME - tRequestTime) < tResponseTimeout);
    
    (* 检测请求上升沿，记录请求时间 *)
    IF bMasterBusy AND NOT bRequestMemory THEN
        tRequestTime := CURRENT_TIME;
    END_IF;
    bRequestMemory := bMasterBusy;
    
END_FUNCTION_BLOCK
```

### 验证读写一致性

```scl
(*
通讯验证流程：

1. 发送频率命令（1000H）
   ↓
2. 等待 5 个周期（给变频器反应时间）
   ↓
3. 读取当前频率（1001H）
   ↓
4. 比对：写入值 = 读取值 ？
   ├─ 相等 → 通讯成功 ✓
   └─ 不等 → 通讯异常 ✗，重试
*)

FUNCTION_BLOCK FB_WriteAndVerify
VAR_INPUT
    iTargetValue : INT;
    iCurrentValue : INT;
    iVerifyDelay : INT := 5;  // 延迟周期数
END_VAR

VAR_OUTPUT
    bVerifySuccess : BOOL;
    bVerifyPending : BOOL;
    iVerifyFailCount : INT;
END_VAR

VAR
    iDelayCounter : INT;
    bWriteValueMemory : INT;
    bVerifying : BOOL;
END_VAR

BEGIN
    IF iTargetValue <> bWriteValueMemory THEN
        (* 写入值变化，开始验证流程 *)
        iDelayCounter := 0;
        bVerifying := TRUE;
        bVerifySuccess := FALSE;
        bWriteValueMemory := iTargetValue;
    END_IF;
    
    IF bVerifying THEN
        IF iDelayCounter < iVerifyDelay THEN
            (* 延迟等待 *)
            iDelayCounter := iDelayCounter + 1;
            bVerifyPending := TRUE;
        ELSE
            (* 开始验证 *)
            IF iCurrentValue = iTargetValue THEN
                bVerifySuccess := TRUE;
                bVerifying := FALSE;
                bVerifyPending := FALSE;
            ELSE
                iVerifyFailCount := iVerifyFailCount + 1;
                bVerifying := FALSE;
                bVerifyPending := FALSE;
                (* 可选：重试 *)
            END_IF;
        END_IF;
    ELSE
        bVerifyPending := FALSE;
    END_IF;
    
END_FUNCTION_BLOCK
```

---

## 故障诊断与恢复

### 故障分类

| 故障类型 | 表现 | 原因 | 恢复方法 |
|---------|------|------|--------|
| **初始化失败** | `loadError=TRUE` | 485 端口不可用、波特率错误 | 重新初始化端口 |
| **通讯超时** | `masterBusy` 一直为真 | 从站无响应、连线断开 | 重新初始化、检查硬件 |
| **通讯错误** | `masterError=TRUE` | CRC 校验失败、数据格式错误 | 重试或增加延迟 |
| **响应异常** | 收到回复但数据错误 | 从站故障、干扰 | 读写验证、重试 |

### 故障恢复流程图

```
监测到故障
    ↓
分类故障类型
    ├─ 初始化失败 → 重新初始化端口
    ├─ 通讯超时 → 强制初始化 + 延长超时时间
    ├─ 通讯错误 → 增加重试次数
    └─ 数据异常 → 写读验证 + 重试
    ↓
记录故障信息（错误代码、发生时间、步号）
    ↓
通知上层应用
    ↓
自动恢复或手动干预
    ↓
恢复成功 → 清除标志，继续正常运行
    ↓
恢复失败 → 进入安全状态，等待手动处理
```

### 故障恢复代码模板

```scl
FUNCTION_BLOCK FB_FaultRecovery
VAR_INPUT
    bCommError : BOOL;
    iErrorCode : INT;
    iMaxRetries : INT := 3;
    tRetryInterval : TIME := T#2000ms;
END_VAR

VAR_OUTPUT
    bRecoveryInProgress : BOOL;
    bRecoverySuccess : BOOL;
    iRetryCount : INT;
END_VAR

VAR
    tLastRetryTime : TIME;
    iCurrentRetryCount : INT;
    eRecoveryState : INT;  // 0: 等待, 1: 重试中, 2: 成功, 3: 失败
END_VAR

BEGIN
    CASE eRecoveryState OF
        0:  (* 等待故障 *)
            IF bCommError THEN
                eRecoveryState := 1;
                iCurrentRetryCount := 0;
                tLastRetryTime := CURRENT_TIME;
                bRecoveryInProgress := TRUE;
            END_IF;
            
        1:  (* 重试中 *)
            IF (CURRENT_TIME - tLastRetryTime) >= tRetryInterval THEN
                IF iCurrentRetryCount < iMaxRetries THEN
                    (* 执行恢复动作 *)
                    (* - 重新初始化
                       - 重新配置
                       - 重新尝试通讯 *)
                    iCurrentRetryCount := iCurrentRetryCount + 1;
                    tLastRetryTime := CURRENT_TIME;
                ELSE
                    (* 重试次数耗尽 *)
                    eRecoveryState := 3;
                    bRecoveryInProgress := FALSE;
                    bRecoverySuccess := FALSE;
                END_IF;
            END_IF;
            
            IF NOT bCommError THEN
                (* 故障已排除，通讯恢复正常 *)
                eRecoveryState := 2;
                bRecoverySuccess := TRUE;
                bRecoveryInProgress := FALSE;
            END_IF;
            
        2:  (* 成功 *)
            eRecoveryState := 0;
            
        3:  (* 失败 *)
            (* 需要手动干预 *)
            eRecoveryState := 0;
    END_CASE;
    
    iRetryCount := iCurrentRetryCount;
    
END_FUNCTION_BLOCK
```

---

## 最佳实践

### 1. 通讯配置建议

```scl
// 推荐配置
VAR
    (* 波特率：9600-19200 之间，不要过高 *)
    baud : UDInt := 9600;
    
    (* 奇偶校验：无校验最稳定 *)
    parity : UInt := 0;  // 0=无校验, 1=奇校验, 2=偶校验
    
    (* 超时时间 *)
    tCommTimeout : TIME := T#3000ms;  // 3秒
    
    (* 轮询频率 *)
    iPollFrequency : INT := 10;  // 10Hz（100ms 一次）
    
    (* 重试次数 *)
    iMaxRetries : INT := 3;
END_VAR
```

### 2. 扫描周期与通讯平衡

```scl
(*
PLC 扫描周期：100ms
Modbus 轮询间隔：100ms（每个周期都可能发送）
实际轮询频率：10Hz（如果始终有请求）

好处：充分利用带宽
风险：如果扫描周期过长，通讯会堆积

解决方案：
- 保持扫描周期在 10-100ms 之间
- 轮询频率不超过 10-20Hz
- 监控请求队列的堆积情况
*)

IF "y1AxisDb".requestBlockedByBusy THEN
    (* 请求被阻塞，说明通讯负荷过高 *)
    (* 可以考虑：
       1. 降低轮询频率
       2. 延长扫描周期
       3. 减少需要读取的寄存器 *)
END_IF;
```

### 3. 监控清单

在 HMI 上显示以下信息：

```scl
"commonDbHmi".h_x_y1CommStatus := "y1AxisDb".masterStatus;
"commonDbHmi".h_i_y1CommHealthScore := "y1AxisDb".iCommHealthScore;
"commonDbHmi".h_f_y1CommSuccessRate := "y1AxisDb".iCommSuccessRate;
"commonDbHmi".h_w_y1CommTimeoutCount := "y1AxisDb".iCommTimeoutCount;
"commonDbHmi".h_w_y1CommErrorCount := "y1AxisDb".iCommErrorCount;

(* 诊断字段 *)
"commonDbHmi".h_i_y1RequestPlanState := "y1AxisDb".requestPlanState;
"commonDbHmi".h_x_y1RequestBlocked := 
    "y1AxisDb".requestBlockedByNotReady OR
    "y1AxisDb".requestBlockedByBusy OR
    "y1AxisDb".requestBlockedByReqActive;
```

### 4. 日志记录

```scl
FUNCTION_BLOCK FB_CommLogger
VAR
    aEventLog : ARRAY[0..99] OF 
    STRUCT
        tEventTime : TIME;
        iEventType : INT;  // 1:成功, 2:错误, 3:超时
        iStep : INT;
        wStatus : WORD;
    END_STRUCT;
    
    iLogIndex : INT := 0;
END_VAR

BEGIN
    (* 记录事件 *)
    aEventLog[iLogIndex].tEventTime := CURRENT_TIME;
    aEventLog[iLogIndex].iEventType := eventType;
    aEventLog[iLogIndex].iStep := step;
    aEventLog[iLogIndex].wStatus := status;
    
    iLogIndex := (iLogIndex + 1) MOD 100;
END_FUNCTION_BLOCK
```

### 5. 应急处理

```scl
(*
当通讯持续失败时的应急策略：

1. 数据保持：使用上一次成功读取的值
2. 安全输出：停止电机、关闭所有输出
3. 报警通知：HMI 红灯闪烁、蜂鸣器报警
4. 恢复流程：提示操作员检查硬件
*)

FUNCTION_BLOCK FB_EmergencyHandler
VAR_INPUT
    bCommFailed : BOOL;
    iFailedDuration : INT;  // 持续失败的周期数
    iEmergencyThreshold : INT := 100;  // 10 秒（100 个 100ms 周期）
END_VAR

VAR_OUTPUT
    bEmergencyMode : BOOL;
    bMotorShutdown : BOOL;
    bAlarmActive : BOOL;
END_VAR

BEGIN
    IF bCommFailed AND (iFailedDuration > iEmergencyThreshold) THEN
        bEmergencyMode := TRUE;
        bMotorShutdown := TRUE;
        bAlarmActive := TRUE;
    ELSIF NOT bCommFailed THEN
        bEmergencyMode := FALSE;
        bMotorShutdown := FALSE;
        bAlarmActive := FALSE;
    END_IF;
    
END_FUNCTION_BLOCK
```

---

## 总结表

| 方面 | 您的设计 | 建议改进 |
|------|--------|--------|
| **通讯流量控制** | ✓ 优秀 | 已有分步轮询 |
| **变化检测** | ✓ 优秀 | 避免轰炸 |
| **超时保护** | ✗ 缺失 | 添加 3s 超时 |
| **自动恢复** | ⚠️ 基础 | 添加自动重初始化 |
| **通讯验证** | ✗ 缺失 | 读写确认 |
| **监控统计** | ✗ 缺失 | 成功率、健康分数 |
| **故障恢复** | ⚠️ 基础 | 分类处理 + 恢复流程 |
| **日志记录** | ✗ 缺失 | 事件日志 |

---

**版本**: 1.0  
**最后更新**: 2026-05-27  
**作者**: SCL Development Team

---

## 相关文档
- [SCL_DEVELOPMENT_SPECIFICATION.md](SCL_DEVELOPMENT_SPECIFICATION.md) - 通用编码规范
- [SCL_SCAN_CYCLE_GUIDE.md](SCL_SCAN_CYCLE_GUIDE.md) - 扫描周期指南

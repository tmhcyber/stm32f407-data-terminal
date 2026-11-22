<p align="center">
  <img src="docs/assets/readme-banner.svg" alt="STM32F407 多总线数据采集与诊断终端" width="100%">
</p>

<p align="center">
  <a href="#快速构建与运行">快速构建</a> ·
  <a href="#核心设计与实现">核心实现</a> ·
  <a href="#系统架构与硬件接线">系统架构</a> ·
  <a href="#freertos-四任务终端">FreeRTOS 四任务</a> ·
  <a href="#modbus-rtu-实板验证">Modbus 8 MS/s</a> ·
  <a href="#实板波形与故障定位">波形与排障</a> ·
  <a href="portfolio/project-portfolio.pdf">六页作品集</a> ·
  <a href="https://github.com/tmhcyber/linux-stm32-gateway">Linux 配套网关</a>
</p>

**STM32F407 数据采集与诊断终端。** 同一工程同时提供裸机（PING/PONG 与 Modbus RTU）及 FreeRTOS V11.1.0 四任务抢占构建，经 I2C1 周期采集 SHT30 温湿度并维护一致性快照，通过 Modbus RTU、RS485、经典 CAN 与 USART1 输出实时数据、三级质量状态及跨复位故障诊断。

---

### 核心实板量化指标

| RS485 一小时连续并测 | 双总线同板 61.5 s 对照 | 8 MS/s 半双工释放时序 | 传感器 NACK 降级与恢复 |
| :---: | :---: | :---: | :---: |
| **36,000 / 36,000** | **600/600 · 60/60** | **6.02 – 6.14 μs** | **320 / 320** |
| 10 Hz 连续 3600 s 零错误应答（前 30 min 与 CAN 并行） | Modbus (8E1) 与 CAN (500k) 并行，裸机与 RTOS 四任务均零丢包 | Saleae 三通道实测：末停止位完成后硬件级精确释放 DE | 注入 `0x44 → 0x45 → 0x44`，`VALID → STALE → OFFLINE → VALID` 平滑恢复 |

<table>
  <tr>
    <td width="63%" valign="top" align="center">
      <img src="evidence/hardware-setup.jpg" width="100%" alt="硬件组成与接线实物">
      <br>
      <sub><b>实板硬件平台</b>：野火 STM32F407ZG 霸天虎 V2、SHT30、USB-RS485、USB-CAN 与 fireDAP 调试器</sub>
    </td>
    <td width="37%" valign="top" align="center">
      <a href="portfolio/project-portfolio.pdf">
        <img src="portfolio/preview.png" width="100%" alt="六页项目作品集封面">
      </a>
      <br>
      <sub><b>六页项目作品集</b>：<a href="portfolio/project-portfolio.pdf">下载 PDF</a> · <a href="portfolio/project-portfolio.html">在线展示页</a></sub>
    </td>
  </tr>
</table>

<a id="快速构建与运行"></a>

> [!TIP]
> **快速构建与验证：** 运行 `python Tools/build_rtos.py` 构建 FreeRTOS 四任务固件并烧录，使用通用 Modbus RTU 主站（`115200 8E1`，从站地址 `1`，功能码 `0x04`）读取输入寄存器 `0~2` 即可获得温度、湿度与质量状态。
> 详细步骤见 [构建与接线](docs/BUILD.md#freertos-四任务终端) · [烧录验证 HEX](evidence/freertos/IndustrialTerminal_RTOS.hex) · [全量验证证据](docs/EVIDENCE.md)。

---

<a id="核心设计与实现"></a>

## 核心设计与实现

围绕多总线实时响应、数据新鲜度一致性及异常可观测性展开，关键模块的设计边界、实板结果与源码入口如下（详见 [设计决策与个人贡献](docs/CONTRIBUTIONS.md)）：

| 模块 | 设计实现与故障排查 | 实板 / 回归结果 | 源码与文档 |
| :--- | :--- | :--- | :--- |
| **RS485 状态与恢复** | 制定半双工收发状态、超时及重同步规则；等待 `TC`（移位寄存器空）释放 `PC0`；11-20 加固异常时中止发送并恢复接收 | `115200 bit/s` 10 Hz 一小时 **36,000/36,000** 零超时、零错误 | [`app_rs485_service.c`](Application/Src/app_rs485_service.c) |
| **时间交错下溢定位** | 从“波形完整但无应答”出发，结合逻辑波形与 Watch 计数推理主循环快照与 ISR 时间交错导致的 `uint32_t` 下溢，限定正向模差 `< 0x80000000UL` | 复现解释全部计数，修复后 **1,000/1,000** 与一小时回归通过 | [`docs/CASE_RS485.md`](docs/CASE_RS485.md) |
| **经典 CAN 队列与协议** | RX ISR 压入有效容量 3 帧的环形队列；业务层校验 `0x123` 请求并编码 5 字节大端快照响应；区分队列满 `drop` 与缺 ACK 手动 `recover` | `500 kbit/s` 1 Hz 30 min **1,800/1,800** 应答；主机测试覆盖 FIFO 不覆盖 | [`app_can_protocol.c`](Application/Src/app_can_protocol.c) · [`bsp_can_rx_queue.c`](BSP/Src/bsp_can_rx_queue.c) |
| **Modbus RTU `0x04`** | `115200 8E1` 从站；编写寄存器起始地址与数量范围校验（防 `65535` 回绕及 `0/126` 越界）；CRC16 分层核对坏帧静默与异常码 | **600/600** 正常读取、**11 类边界/异常**全通过、**320/320** NACK 恢复 | [`mb_rtu.c`](Middlewares/Modbus/Src/mb_rtu.c) · [`app_modbus_registers.c`](Application/Src/app_modbus_registers.c) |
| **FreeRTOS 邮箱与四任务** | 按“只消费最新值”策略采用容量 1 `xQueueOverwrite` 覆盖邮箱；四任务按监控/通信/采集/上报分级，短临界区共享快照与集中喂狗 | 同板 `61.5 s` 并行 Modbus **600/600** + CAN **60/60**；堆余 `20,504 B` | [`app_rtos_runtime.c`](Core/Src/app_rtos_runtime.c) · [`app_queue_experiment.c`](Experiments/FreeRTOS_Queue/Application/Src/app_queue_experiment.c) |
| **Fault 与 IWDG 门控** | Fault 现场含校验存入 CCM UNINIT RAM 并支持跨 NRST 单次消费；按 `EXC_RETURN` 区分基本/FPU PSP 帧；IWDG 三态门控（ALLOW/HOLD/LATCH） | 通信/采集/上报任务停滞均在 **2.00–2.13 s** 触发 IWDG 自动重启恢复 | [`app_watchdog_gate.c`](Application/Src/app_watchdog_gate.c) · [`docs/RTOS.md`](docs/RTOS.md) |

---

<a id="系统架构与硬件接线"></a>

## 系统架构与硬件接线

### 跨端三阶段系统架构

裸机与四任务终端共享同一套 SHT30 采集状态机、一致性快照、通信协议栈与 Fault/IWDG 健康门控，并通过 `USART1` 无缝对接独立 [Linux C11 采集与诊断网关](https://github.com/tmhcyber/linux-stm32-gateway)；`FreeRTOS_Queue` 工程专门验证单格覆盖邮箱的新鲜度语义：

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/architecture-overview-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="docs/assets/architecture-overview-light.svg">
    <img alt="跨端三阶段系统架构（STM32F407 设备端 → FreeRTOS 四任务 → Linux C11 网关）" src="docs/assets/architecture-overview-light.svg" width="100%">
  </picture>
</p>

### 实板外设与引脚拓扑

```mermaid
flowchart LR
    classDef core fill:#0F3A5D,stroke:#0284C7,color:#ffffff,stroke-width:1.5px;
    classDef peri fill:#F0F9FF,stroke:#0369A1,color:#0F3A5D,stroke-width:1.2px;

    MCU["STM32F407ZG<br/>霸天虎 V2"] <-->|"I2C1 · PB8 SCL / PB9 SDA"| S["SHT30<br/>3V3 / GND · 0x44"]
    MCU -->|"USART1 · PA9 / J80<br/>115200 8N1"| U["板载 CH340<br/>PC 遥测与诊断串口"]
    MCU <-->|"USART2 · PA2 TX / PA3 RX<br/>PC0 DE · Modbus 115200 8E1"| R["板载 RS485 收发器<br/>A / B / 共地 → USB-RS485 → PC"]
    MCU <-->|"CAN2 · PB13 TX / PB12 RX<br/>500 kbit/s"| C["板载 CAN 收发器 · J13<br/>CANH / CANL / 共地 → USB-CAN → PC"]

    class MCU core;
    class S,U,R,C peri;
```

J40 供电与 RS485 跳帽、引脚复用及 CAN 端接配置见 [接线与运行说明](docs/BUILD.md#已记录的接线)。

---

<a id="freertos-四任务终端"></a>

## FreeRTOS 四任务终端

采集任务独占 I2C 并在短临界区内更新一致快照，通信任务由 ISR 登记 `TIM2` 微秒时间戳后以任务通知唤醒处理 Modbus 与 CAN，上报任务消费快照与事件经 `USART1` 上行，监控任务跟踪各任务进度并集中控制 IWDG。

| 实板场景 | 2026-11-20 实测结果 |
| :--- | :--- |
| **双总线并行与采集上报** | `61.514 s` 内取得 Modbus **600/600**、CAN **60/60** 有效应答、61 条遥测与 12 条诊断（板端错包/丢弃 0） |
| **传感器 NACK 和恢复** | **320/320** 次读取成功，质量随采集状态从 `VALID → STALE (20) → OFFLINE (108) → VALID` 平滑恢复 |
| **任务停滞与异常现场** | 通信（Prio 3）、采集（Prio 2）和上报（Prio 1）分别验证挂起停喂与 **2.00–2.13 s** 自动重启；基本（`0xFFFFFFFD`）/ FPU（`0xFFFFFFED`）PSP 帧均恢复故障 PC |
| **Linux C11 网关对接** | 30 s 实测 29 条遥测与 6 条诊断全部入库，29 条遥测全部获 MQTT QoS 1 `PUBACK` |

[任务架构](docs/RTOS.md#四任务数据采集终端) · [实板对照与恢复记录](evidence/freertos/README.md) · [烧录验证 HEX](evidence/freertos/IndustrialTerminal_RTOS.hex)

---

<a id="modbus-rtu-实板验证"></a>

## Modbus RTU 实板验证

PC 主站 → USB-RS485 → STM32 → SHT30 数据快照（从站地址 **1**，**115200 8E1**，功能码 **0x04**），输入寄存器 `0~2`（30001~30003）映射温度（`int16` 0.01 ℃）、湿度（`uint16` 0.01 %RH）与质量状态 0–3。

| 验证内容 | 实测结果（2026-11-15 基线） |
| :--- | :--- |
| **正常连续读取** | **600/600 成功，0 通信错误**（10 Hz，60.120 s；PC 往返 RTT 中位 `5.834 ms`、P95 `6.749 ms`） |
| **异常请求与恢复** | **11 个边界/异常场景通过**（功能码 `01`、越界/回绕 `02`、数量 `0/126` `03` 及损坏帧静默），随后正常读取立即恢复 |
| **采集 NACK 与恢复** | 运行时地址注入 `0x44→0x45→0x44`，**320/320 读取成功**（保留最近样本 `30.12 ℃ / 41.29 %RH`） |
| **RS485 方向波形** | Saleae `8 MS/s` 采样 10 组事务：末停止位完成后 **6.02～6.14 μs** 内释放 `PC0` DE |
| **Linux 网关兼容** | 5 s 暖机 + 30 s 测试：29 条遥测、6 条诊断入库，29 条遥测全获 MQTT `PUBACK` |

![Modbus 请求、应答与 RS485 方向实测](evidence/modbus/waveform/timing.png)

> `D0 = PA3 RX`、`D1 = PA2 TX`、`D2 = PC0 DE`：10 组事务 80 请求字节、110 应答字节与 PC 收发记录逐字节一致；采样分辨率 `0.125 μs`。

[报文、故障恢复与波形证据](evidence/modbus/README.md) · [寄存器表与复现步骤](docs/MODBUS_RTU.md) · [源码及固件哈希核验](evidence/modbus/MANIFEST.json)

---

<a id="实板波形与故障定位"></a>

## 实板波形与故障定位

### RS485 `TC` 方向释放与无符号下溢排障

![RS485实测波形：先接收请求，再切换方向发送应答](evidence/rs485_tc.png)

- **精确方向切换**：必须等待 `TC`（发送移位寄存器空、末停止位完成）再拉低 `PC0` 释放总线；`TXE` 仅表示数据寄存器空，不能用于半双工释放。9 字节 `115200 8N1` 理论线时 `0.781 ms`，实测方向高电平约 `0.80 ms`。
- **独立故障闭环**：针对「波形完整但 PING 无响应」，由 `RX=9 / 帧=1 / 字节间超时=1 / 语义无效=1` 推导出主循环先取 `now_ms=1000` 而 ISR 随后写 `rx_tick=1001` 的交错顺序，`uint32_t(1000 - 1001)` 触发假超时清除首字节 `'V'`。改用正向模差 `< 0x80000000UL` 后回归通过。[查看完整故障分析](docs/CASE_RS485.md)

### 经典 CAN 可观察验证（PCAN-View）

<table>
  <tr>
    <td width="58%" valign="top">
      <img src="evidence/can_periodic.png" width="100%" alt="CAN 1Hz 周期收发 PCAN-View 实测截图">
    </td>
    <td width="42%" valign="top">
      <b>帧定义与实板解码示例</b>
      <ul>
        <li><b>请求帧</b>：标准帧 <code>ID 0x123</code>，<code>DLC=1</code>，载荷 <code>01</code></li>
        <li><b>响应帧</b>：<code>ID 0x322</code>，<code>DLC=5</code>（质量 1B + 温度 2B + 湿度 2B，大端）</li>
        <li><b>实测报文</b>：<code>01 0B 9A 16 62</code> → <code>VALID</code>，<code>29.70 ℃</code>，<code>57.30 %RH</code></li>
        <li><b>88 次连续核对</b>：发送 <code>8→96</code>、接收 <code>4→92</code>（增量均为 88），队列满 <code>drop</code> 与缺 ACK 手动 <code>recover</code> 均通过</li>
      </ul>
    </td>
  </tr>
</table>

<details>
<summary><b>展开：RS485 早期初始化修正后的单轮调试 Watch 截图（2026-09-04）</b></summary>

![RS485初始化修正后的单轮应答调试计数](evidence/rs485_final_watch.png)

上图为 2026-09-04 初始化修正后的单轮调试计数；2026-10-22 的 1,000 轮与一小时长测结果见下方归档基线。

</details>

<details>
<summary><b>展开：RS485 / CAN 一小时并行长测与主机自动化基线（2026-10-22 · v1.0-bench）</b></summary>

<!-- TEST_RESULTS_BEGIN -->
## RS485 / CAN 通信验证（2026-10-22）

| 日期 | 提交（测试基线） | 测试项目 | 规模 | 结果 | 日志 |
| --- | --- | --- | --- | --- | --- |
| 2026-10-22 | `9688122+dirty` | RS485 连续应答 | 1000轮PING/PONG | 通过：1000/1000 | [日志](docs/TestRecords/2026-10-22_communication_01/rs485_1000.md) |
| 2026-10-22 | `9688122+dirty` | RS485 一小时通信 | 10 Hz，3600.000571秒；前30分钟双总线并行 | 通过：36000/36000 | [日志](docs/TestRecords/2026-10-22_communication_01/rs485_1hour.md) |
| 2026-10-22 | `9688122+dirty` | CAN 周期请求 | 500 kbit/s、1 Hz、约30分钟；与RS485并行 | 通过：1800/1800应用应答 | [日志](docs/TestRecords/2026-10-22_communication_01/can_1800.md) |
| 2026-10-22 | `9688122+dirty` | 主机侧自动化检查 | Python 119项；生产C 477项断言；CAN 16个诊断场景及相关测试组 | 全部通过 | [日志](docs/TestRecords/2026-10-22_host_01/README.md) |

通信测试的PC超时、错误、跳过时隙均为0；前30分钟RS485与CAN双总线并行，同时保持温湿度采集上报。主机检查覆盖基础与协议工具83项、通信工具18项、FreeRTOS观察工具18项及生产C 477项断言。

源码与实测记录归档于 **`v1.0-bench`**。表中保留测试当天的提交状态，实测固件与标签内文件的对应关系见[版本映射](SNAPSHOT.md)。
<!-- TEST_RESULTS_END -->

</details>

---

## 工程结构与模块入口

```text
stm32f407-data-terminal/
├── Core/             # MCU 初始化、中断入口与 FreeRTOS 四任务调度 (app_rtos_runtime.c)
├── Application/      # SHT30 状态机、RS485/CAN/Modbus 业务映射与 IWDG 门控
├── BSP/              # 板级引脚、RS485 TIM2/TC 驱动与 CAN RX 环形队列
├── Components/       # 器件级驱动 (SHT30 I2C 驱动)
├── Drivers/          # ST 官方 CMSIS 与 STM32F4xx HAL 库
├── Middlewares/      # Modbus RTU 协议核心与 FreeRTOS V11.1.0 内核
├── Experiments/      # 独立 FreeRTOS_Queue 单格覆盖邮箱实验工程
├── Tests/ & Tools/   # 主机 C 断言测试、Python 联调与发布一致性校验工具
├── docs/ & evidence/ # 架构/构建/排障文档及逻辑波形、Watch 与 PCAN 实板证据
└── portfolio/        # 六页工程项目作品集 (PDF / HTML 在线预览 / 封面)
```

| 内容 | 入口 |
| :--- | :--- |
| 接线、编译下载、PC 工具和测试命令 | [运行说明](docs/BUILD.md) |
| Modbus RTU 帧、CRC 与异常响应 | [协议核心](Middlewares/Modbus/Src/mb_rtu.c) · [业务映射](Application/Src/app_modbus_registers.c) |
| RS485 收发状态与时间判断 | [应用源码](Application/Src/app_rs485_service.c) |
| CAN 请求校验、编码与接收队列 | [协议源码](Application/Src/app_can_protocol.c) · [队列源码](BSP/Src/bsp_can_rx_queue.c) |
| 异常记录与看门狗刷新条件 | [运行健康判断](Application/Src/app_watchdog_gate.c) |
| FreeRTOS 任务调度与覆盖邮箱 | [四任务源码](Core/Src/app_rtos_runtime.c) · [邮箱源码](Experiments/FreeRTOS_Queue/Application/Src/app_queue_experiment.c) · [设计与实测](docs/RTOS.md) |
| 实板日志、波形与设计取舍 | [验证证据](docs/EVIDENCE.md) · [贡献说明](docs/CONTRIBUTIONS.md) |
| 项目作品集与 Linux 配套仓库 | [六页作品集 PDF](portfolio/project-portfolio.pdf) · [在线展示页](portfolio/project-portfolio.html) · [linux-stm32-gateway](https://github.com/tmhcyber/linux-stm32-gateway) |

第三方组件与许可见 [THIRD_PARTY.md](THIRD_PARTY.md)。

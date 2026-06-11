# Research: sources/bpf-next/drivers/tty/serial/uartlite.c

Source group: `group-003390-e65b13446af5`
Grouped report: `Docs/researches/groups/group-003390-e65b13446af5_research.md`

## `sources/bpf-next/drivers/tty/serial/uartlite.c`
- Purpose: serial driver for Xilinx UARTLite controllers, supporting multiple instances (`CONFIG_SERIAL_UARTLITE_NR_UARTS`), OF binding, console, earlycon, polling, and runtime PM.
- Core private state is `struct uartlite_data`: runtime-selected MMIO endianness ops (`uartlite_reg_ops`), optional clock handle, synthesized baud, and fixed line-format flags from DT.
- Important symbols/configuration: `ULITE_STATUS_*`/`ULITE_CONTROL_*` define a tiny 4-register device model; `ulite_ports[]` is the global port table; `ULITE_MAJOR/MINOR` become dynamic when configured for more than four UARTs.
- RX/TX path is simple PIO: `ulite_isr()` loops until neither `ulite_receive()` nor `ulite_transmit()` makes progress, then pushes the tty flip buffer once if any work occurred.
- Device-tree integration in `ulite_probe()` reads `port-number`, `current-speed`, `xlnx,use-parity`, `xlnx,odd-parity`, and `xlnx,data-bits`; unsupported framing choices are masked out later in `ulite_set_termios()` so the tty view matches synthesized hardware.
- Resource/PM integration: optional `s_axi_aclk`, autosuspend runtime PM, `ulite_pm()` serial-core callback, and suspend/resume wrappers that delegate to `uart_suspend_port()`/`uart_resume_port()`.
- Console path is extensive: standard console write/setup, early console declarations for multiple compatible strings, and optional poll-mode hooks.
- Risks: `clk_enable()`/`clk_disable()` are called even when `pdata->clk` may be `NULL` after optional lookup failure, so correctness depends on clock API NULL tolerance. Endianness probing writes to control/status during `ulite_request_port()`, so probing itself has side effects on live hardware.
- Study notes: unlike many drivers here, the global `uart_driver` is registered once in module init and ports are assigned dynamically with `ulite_assign()`.

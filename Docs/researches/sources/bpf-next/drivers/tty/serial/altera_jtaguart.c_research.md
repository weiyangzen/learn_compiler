# Research: sources/bpf-next/drivers/tty/serial/altera_jtaguart.c

Source group: `group-003379-a7cc5a864ada`
Grouped report: `Docs/researches/groups/group-003379-a7cc5a864ada_research.md`

## `sources/bpf-next/drivers/tty/serial/altera_jtaguart.c`
- Purpose: standalone serial driver for Altera JTAG UART, not 8250-based, with normal UART driver registration plus console and earlycon support.
- Important symbols/config: defines JTAG UART register layout and status/control bit masks. `altera_jtaguart_tx_space()` and `altera_jtaguart_interrupt()` are central datapath helpers. `altera_jtaguart_ops` implements a minimal `uart_ops` set. Console path optionally supports bypass mode (`CONFIG_SERIAL_ALTERA_JTAGUART_CONSOLE_BYPASS`) that drops output if there is no JTAG activity/connection.
- Dependencies: `serial_core`, platform resources or platform data (`struct altera_jtaguart_platform_uart`), MMIO access, device tree match `"altr,juart-1.0"`, and optional console/earlycon infrastructure.
- Integration role: independent serial stack using `uart_register_driver()` / `uart_add_one_port()` rather than `serial8250_register_8250_port()`. It allocates exactly one port (`ALTERA_JTAGUART_MAXPORTS 1`) and exposes device name `ttyJ`.
- Risks: flow control/modem control are largely stubbed out (`set_mctrl`, `break_ctl` empty, fixed carrier/DSR/CTS). Probe uses plain `ioremap()` rather than devm mapping and assumes one fixed-size register window. Console bypass mode intentionally loses data when host connection activity is absent.
- Study notes: contrast with `altera_uart.c`; both are Altera-specific but one is JTAG-hosted and extremely minimal, while the other is a more conventional UART with timer-based polling fallback.

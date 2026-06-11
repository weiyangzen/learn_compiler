# Research: sources/bpf-next/drivers/tty/serial/mcf.c

Source group: `group-003383-efe26ac21a60`
Grouped report: `Docs/researches/groups/group-003383-efe26ac21a60_research.md`

## `sources/bpf-next/drivers/tty/serial/mcf.c`
- Purpose: Freescale ColdFire on-chip UART driver with platform-data based port discovery, optional console support, and RS485 mode control.
- Important symbols: `struct mcf_uart`, `mcf_uart_ops`, RX/TX handlers `mcf_rx_chars()` / `mcf_tx_chars()`, interrupt handler `mcf_interrupt()`, RS485 callback `mcf_config_rs485()`, static `mcf_ports[10]`.
- Dependencies/configuration: Uses ColdFire-specific register/header definitions (`mcfuart.h`, `mcfsim.h`) and platform data `struct mcf_platform_uart`. Console support under `CONFIG_SERIAL_MCF_CONSOLE`.
- Integration role: Probe iterates platform-provided port descriptors, populates static `mcf_ports[]`, and registers each with serial core. TX/RX interrupts are enabled via a mirrored interrupt mask `pp->imr`; RS485 support toggles `TXRTS` behavior in mode registers.
- Risks: `mcf_config_port()` calls `request_irq()` directly rather than `startup()`, so IRQ lifetime differs from many drivers. `mcf_set_termios()` explicitly notes missing initialization of `read_status_mask`/`ignore_status_mask`; RX error filtering may therefore be incomplete. Modem control relies on board-specific macros that may be stubs.
- Study notes: Console and runtime device names intentionally share `ttyS`; this is an old-style embedded serial driver that assumes always-present internal UARTs and platform data instead of DT.

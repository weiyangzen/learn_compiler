# Research: sources/bpf-next/drivers/tty/serial/men_z135_uart.c

Source group: `group-003383-efe26ac21a60`
Grouped report: `Docs/researches/groups/group-003383-efe26ac21a60_research.md`

## `sources/bpf-next/drivers/tty/serial/men_z135_uart.c`
- Purpose: Driver for MEN 16z135 high-speed UART cores on the MCB bus, with large RX/TX FIFOs, modem-status handling, and configurable IRQ FIFO thresholds.
- Important symbols: `struct men_z135_port`, register helpers `men_z135_reg_set()` / `men_z135_reg_clr()`, IRQ handler `men_z135_intr()`, FIFO helpers `get_rx_fifo_content()`, `men_z135_handle_rx()`, `men_z135_handle_tx()`, module params `txlvl`, `rxlvl`, `align`, `rx_timeout`.
- Dependencies/configuration: Built on `mcb` subsystem instead of platform/PCI, serial core, MMIO FIFO RAM access, and module parameters controlling FIFO trigger levels and alignment policy.
- Integration role: Probe allocates a per-port page-sized RX bounce buffer, sets up `uart_port`, and lets serial core trigger `request_port()`/`startup()`. RX copies bulk FIFO contents from device RAM into the flip buffer and acknowledges the consumed byte count via `RX_CTRL`.
- Risks: Global `line` counter is decremented on remove, so hotplug/removal order could recycle indices awkwardly. `set_termios()` builds `lcr` by ORing fields without clearing previous bits first. `verify_port()` always rejects user-supplied reconfiguration. TX alignment mode is hardware-specific and could affect throughput/latency tradeoffs.
- Study notes: This file is worth reading for its split FIFO RAM model: RX/TX data use memory windows while control and status sit in separate registers, unlike conventional 16550-style FIFOs.

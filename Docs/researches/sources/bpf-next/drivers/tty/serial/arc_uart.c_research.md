# Research: sources/bpf-next/drivers/tty/serial/arc_uart.c

Source group: `group-003380-97bfef119cab`
Grouped report: `Docs/researches/groups/group-003380-97bfef119cab_research.md`

## `sources/bpf-next/drivers/tty/serial/arc_uart.c`
- Purpose: minimal ARC on-chip UART driver for `ttyARC`, with dynamic TX-interrupt enablement, simple RX/TX handling, OF-based discovery, and early console support.
- Important symbols/config: word-aligned 8-bit register definitions (`R_DATA`, `R_STS`, `R_BAUDL`, `R_BAUDH`), status/IRQ bits (`RXIENB`, `TXIENB`, `RXEMPTY`, `TXEMPTY`), `struct arc_uart_port`, and `arc_serial_pops`.
- Dependencies: platform driver + OF resources (`clock-frequency`, `current-speed`, `serial` alias), serial core, TTY layer, optional console/earlycon.
- Integration role: probe maps MMIO, pulls the clock and boot baud from DT, fills the static `arc_uart_ports[]`, and registers each port with serial core; IRQ handler demultiplexes RX and TX from one status register and toggles TX interrupts on demand.
- Risks: `arc_serial_set_termios()` calculates the requested `baud` but programs the divisor from `uart->baud` (boot/DT speed), so runtime baud changes appear ineffective; `arc_serial_poll_getchar()` waits on `RXEMPTY` in a way that looks inverted relative to the register semantics; no real modem-control, break transmit, or hardware flow control support.
- Study notes: the driver is intentionally small; the core behavior is in `arc_serial_tx_chars()`, `arc_serial_rx_chars()`, and the ISR state-machine comment block.

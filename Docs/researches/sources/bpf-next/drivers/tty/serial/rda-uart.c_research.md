# Research: sources/bpf-next/drivers/tty/serial/rda-uart.c

Source group: `group-003386-01eff32783bd`
Grouped report: `Docs/researches/groups/group-003386-01eff32783bd_research.md`

## `sources/bpf-next/drivers/tty/serial/rda-uart.c`
Purpose: Minimal serial-core driver for the RDA8810PL UART, using MMIO, interrupt-driven RX/TX, optional console and earlycon support, and clock-rate-based baud programming.

Important symbols/configuration:
- `struct rda_uart_port` adds only a `clk *` around `struct uart_port`; global `rda_uart_ports[3]` is the device registry.
- Register bitfields define FIFO occupancy, IRQ causes, flow control, loopback, parity, and FIFO reset behavior.
- Main ops: `rda_uart_set_termios`, `rda_uart_send_chars`, `rda_uart_receive_chars`, `rda_interrupt`, `rda_uart_startup/shutdown`.
- Baud is set by `clk_set_rate(clk, baud * 8)` in `rda_uart_change_baudrate`; driver treats UART clock as directly programmable.
- Console support is under `CONFIG_SERIAL_RDA_CONSOLE`; earlycon uses `OF_EARLYCON_DECLARE`.

Dependencies/integration:
- Pure serial-core/platform-driver integration: `uart_add_one_port`, `request_irq`, `of_alias_get_id`, `uart_set_options`, `uart_console_write`.
- DT compatible is only `"rda,8810pl-uart"`.
- Port registration assumes fixed maximum count `RDA_UART_PORT_NUM = 3`.

Risks:
- `rda_uart_tx_empty()` returns `TIOCSER_TEMT` when `RDA_UART_TX_FIFO_MASK` is nonzero, which appears inverted relative to “empty”; worth validating against hardware semantics.
- Shutdown disables hardware and stops RX/TX but does not `free_irq()`, unlike startup’s `request_irq()`, so lifecycle symmetry looks suspect.
- Interrupt handler checks `IRQ_CAUSE` bits using mask names rather than `_U` status names; the register layout suggests potential mismatch unless hardware aliases them.
- `release_port` mixes `devm_release_mem_region`/`devm_iounmap`, an uncommon pairing that deserves scrutiny.

Study notes:
- Driver is intentionally small: no DMA, no runtime PM, no RS485, no modem-status IRQ processing beyond RTS/CTS state reads.
- Good file for comparing “basic serial-core driver” patterns against the more complex Qualcomm/Samsung implementations.

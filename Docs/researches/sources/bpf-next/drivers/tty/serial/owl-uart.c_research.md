# Research: sources/bpf-next/drivers/tty/serial/owl-uart.c

Source group: `group-003385-7634b4d635dd`
Grouped report: `Docs/researches/groups/group-003385-7634b4d635dd_research.md`

## `sources/bpf-next/drivers/tty/serial/owl-uart.c`
- Purpose: Actions Semi Owl-family UART driver with platform/DT probing, serial core integration, console support, earlycon, and optional console polling.
- Important symbols: `OWL_UART_CTL/RXDAT/TXDAT/STAT` registers; `struct owl_uart_port` wraps `uart_port` plus a clock; per-SoC FIFO sizes come from `struct owl_uart_info` selected through DT match data (`s500` vs `s900`).
- Data path: `owl_uart_receive_chars()` drains RX until `RFEM`, maps status bits into tty flags, handles limited error reporting (`RXST` cannot distinguish parity/frame precisely), and pushes the flip buffer; `owl_uart_send_chars()` uses `uart_port_tx()` while `TFFU` is clear.
- Control/configuration: `owl_uart_set_termios()` programs word length, stop bits, parity, auto flow control (`AFE`), and changes baud by retuning the clock to `baud * 8` in `owl_uart_change_baudrate()`.
- Integration role: DT alias decides line number; probe gets MMIO, IRQ, clock, optional FIFO size match data, then registers via `uart_add_one_port`; console path reuses the normal register interface and explicitly disables IRQs during writes.
- Dependencies: Linux clock framework, OF matching/aliasing, `readl_poll_timeout_atomic()` for poll console TX, serial core helpers (`uart_console_write`, `uart_set_options`, `uart_prepare_sysrq_char`).
- Risks/study notes: clock-as-baud-generator coupling is unusual and means clock API correctness matters for every baud change; `read_status_mask` is only ORed in `set_termios()` and not visibly reset first; resource helpers mix devm mapping with explicit request/release callbacks, so lifetime assumptions should be checked if the port is reconfigured.

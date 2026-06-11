# Research: sources/bpf-next/drivers/tty/serial/timbuart.h

Source group: `group-003390-e65b13446af5`
Grouped report: `Docs/researches/groups/group-003390-e65b13446af5_research.md`

## `sources/bpf-next/drivers/tty/serial/timbuart.h`
- Purpose: local hardware definition header for the Timberdale UART driver.
- Important configuration: FIFO size is fixed at `2048`; register offsets define RX/TX FIFO, interrupt enable/pending/status, control, and baud selection registers.
- Key control bits: `TIMBUART_CTRL_RTS`, `TIMBUART_CTRL_CTS`, `TIMBUART_CTRL_FLSHTX`, `TIMBUART_CTRL_FLSHRX`.
- Key interrupt/status bits: `TXBF`, `TXBAE`, `CTS_DELTA`, `RXDP`, `RXBAF`, `RXBF`, `RXTT`, `RXBNAE`, `TXBE`; grouped masks `RXFLAGS` and `TXFLAGS` drive most ISR logic in `timbuart.c`.
- Integration role: provides the complete device ABI visible to the driver; no abstractions beyond macros.
- Device-numbering config is hard-coded with `TIMBUART_MAJOR 204` and `TIMBUART_MINOR 192`, matching the single-port `uart_driver` setup.
- Risk/study note: the header is narrowly scoped and hardware-specific; any register-layout mismatch would directly break ISR, flush, and baud programming logic because the `.c` file uses these constants everywhere without runtime probing.

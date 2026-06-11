# Research: sources/bpf-next/drivers/tty/serial/altera_uart.c

Source group: `group-003379-a7cc5a864ada`
Grouped report: `Docs/researches/groups/group-003379-a7cc5a864ada_research.md`

## `sources/bpf-next/drivers/tty/serial/altera_uart.c`
- Purpose: standalone driver for the Altera/Nios UART IP, with interrupt or timer-polled operation, console, and earlycon support.
- Important symbols/config: `struct altera_uart` extends `uart_port` with timer, local modem-signal shadow, and interrupt-mask mirror. Core helpers are `altera_uart_readl/writel()`, `altera_uart_update_ctrl_reg()`, `altera_uart_rx_chars()`, `altera_uart_tx_chars()`, and `altera_uart_interrupt()`. `altera_uart_ops` provides a full `uart_ops` implementation including console-poll hooks.
- Dependencies: `serial_core`, platform or DT-provided MMIO/IRQ/clock-frequency, optional polling if no IRQ exists, OF match `"altr,uart-1.0"`, and Kconfig values `CONFIG_SERIAL_ALTERA_UART_MAXPORTS` / `CONFIG_SERIAL_ALTERA_UART_BAUDRATE`.
- Integration role: another non-8250 driver registered through `uart_register_driver()`. It owns its own major/minor range (`ttyAL`) and does not use the 8250 core at all.
- Risks: termios support is intentionally limited; `set_termios()` only recomputes baud/divisor and comments that read/ignore status masks still need proper initialization for parity/break handling. Without IRQ, periodic timer polling is used, which changes latency/CPU behavior. Port slot assignment for `pdev->id == -1` scans for a free static slot.
- Study notes: useful contrast with `altera_jtaguart.c`: this driver handles richer UART status/error bits, optional modem signals, and no-IRQ operation. It is a standalone `uart_port` implementation rather than a thin hardware adapter over the 8250 core.

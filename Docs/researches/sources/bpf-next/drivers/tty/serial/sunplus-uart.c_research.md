# Research: sources/bpf-next/drivers/tty/serial/sunplus-uart.c

Source group: `group-003389-183dac927102`
Grouped report: `Docs/researches/groups/group-003389-183dac927102_research.md`

## `sources/bpf-next/drivers/tty/serial/sunplus-uart.c`
Platform UART driver for Sunplus SoCs (`sunplus,sp7021-uart`), with a local 8250-like but non-compatible register model. Important symbols are the `SUP_UART_*` register/bit definitions, `struct sunplus_uart_port`, the standard `uart_ops`, console/earlycon hooks, and probe-time clock/reset setup with devm cleanup actions. It integrates through `uart_register_driver` plus a DT platform driver, using serial aliases for line numbering and optional console support. Risks/study notes: the code mixes local status bits with some generic `serial_reg.h` constants, receive handling does in-IRQ flip-buffer pushing, and the driver relies on comments about posted-write ordering instead of explicit readbacks; follow `sunplus_uart_probe`, `sunplus_set_termios`, and the IRQ TX/RX paths.

# Research: sources/bpf-next/arch/mips/rb532/serial.c

Source group: `group-000797-d915b358bea5`
Grouped report: `Docs/researches/groups/group-000797-d915b358bea5_research.md`

## `sources/bpf-next/arch/mips/rb532/serial.c`
- Purpose: early serial-port setup for the on-chip UART.
- Key symbols: `rb532_uart` `struct uart_port`, `setup_serial_port()`.
- Dependencies/integration: uses `early_serial_setup()`, fixed KSEG1 UART mapping, and `idt_cpu_freq` as `uartclk`. Registered by `arch_initcall`.
- Risks/study notes: this is early-console plumbing only; later runtime UART registration is separately done through the `serial8250` platform device in `devices.c`.

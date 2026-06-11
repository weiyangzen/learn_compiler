# Research: sources/bpf-next/arch/mips/loongson2ef/common/serial.c

Source group: `group-000792-f825c876a8c4`
Grouped report: `Docs/researches/groups/group-000792-f825c876a8c4_research.md`

## `sources/bpf-next/arch/mips/loongson2ef/common/serial.c`
Purpose: machine-type-dependent 8250 UART platform registration. `uart8250_data[]` selects either port-I/O or MMIO templates per `mips_machtype`, `serial_init()` patches `mapbase/membase` or `iobase` from `loongson_uart_base`, null-terminates the port table, and registers `serial8250`. Risk: correct UART behavior depends on earlier `prom_init_loongson_uart_base()` and exact machine typing.

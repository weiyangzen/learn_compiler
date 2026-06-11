# Research: sources/bpf-next/arch/mips/loongson2ef/common/uart_base.c

Source group: `group-000792-f825c876a8c4`
Grouped report: `Docs/researches/groups/group-000792-f825c876a8c4_research.md`

## `sources/bpf-next/arch/mips/loongson2ef/common/uart_base.c`
Purpose: chooses the physical UART base per machine type and sets up early printk. `prom_init_loongson_uart_base()` maps board models to either PCI I/O legacy ports or LPC serial, computes uncached `_loongson_uart_base`, exports both globals, and calls `setup_8250_early_printk_port()`. Study note: this is the bridge between machine detection and later `serial.c` runtime registration.

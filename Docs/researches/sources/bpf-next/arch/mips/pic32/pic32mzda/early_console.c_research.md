# Research: sources/bpf-next/arch/mips/pic32/pic32mzda/early_console.c

Source group: `group-000796-817565307148`
Grouped report: `Docs/researches/groups/group-000796-817565307148_research.md`

## `sources/bpf-next/arch/mips/pic32/pic32mzda/early_console.c`
Purpose: early UART setup and `prom_putchar()` for PIC32MZDA. Key symbols: command-line parsers `get_port_from_cmdline()` / `get_baud_from_cmdline()`, pin setup `configure_uart_pins()`, UART setup `configure_uart()`, `fw_init_early_console()`, and `prom_putchar()`. Dependencies: early pin PPS helpers, early clock helper `pic32_get_pbclk()`, firmware cmdline access, and PIC32 UART MMIO layout. Integration role: optional early printk path before full serial driver/pinctrl stack exists. Risks/study notes: only ports 1 and 5 are supported; cmdline parsing is ad hoc and tied to `earlyprintk=ttySx,baud` style strings.

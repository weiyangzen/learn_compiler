# Research: sources/bpf-next/arch/mips/ralink/early_printk.c

Source group: `group-000796-817565307148`
Grouped report: `Docs/researches/groups/group-000796-817565307148_research.md`

## `sources/bpf-next/arch/mips/ralink/early_printk.c`
Purpose: raw early UART output for Ralink SoCs. Key symbols: SoC-dependent `EARLY_UART_BASE`, MT7628-specific UART base probing `find_uart_base()`, and `prom_putchar()`. Dependencies: fixed MMIO/KSEG1 mappings, `UART_LSR_THRE`, and compile-time SoC selection. Integration role: provides printk before serial driver/clock frameworks are ready. Risks/study notes: base-address logic is partly compile-time and partly runtime; MT7628 scans up to three UART blocks by checking nonzero LCR.

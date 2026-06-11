# Research: sources/bpf-next/arch/mips/bcm63xx/early_printk.c

Source group: `group-000768-cdd27867ef76`
Grouped report: `Docs/researches/groups/group-000768-cdd27867ef76_research.md`

## `sources/bpf-next/arch/mips/bcm63xx/early_printk.c`
Purpose: minimal early UART0 output for BCM63xx. Important symbols: `wait_xfered()` polling `UART_IR_TXEMPTY`, `prom_putchar()`. Dependencies: `bcm_uart0_readl/writel` accessors and UART register macros. Integration: early printk path before full serial driver setup. Risks/study notes: tight busy-wait with no timeout.

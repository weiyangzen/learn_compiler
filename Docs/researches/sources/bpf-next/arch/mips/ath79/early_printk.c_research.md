# Research: sources/bpf-next/arch/mips/ath79/early_printk.c

Source group: `group-000768-cdd27867ef76`
Grouped report: `Docs/researches/groups/group-000768-cdd27867ef76_research.md`

## `sources/bpf-next/arch/mips/ath79/early_printk.c`
Purpose: pre-console UART output for ath79 boot/debug. Important symbols: `_prom_putchar`, SoC-specific backends `prom_putchar_ar71xx()`/`prom_putchar_ar933x()`, `prom_enable_uart()`, lazy init in `prom_putchar()`. Dependencies: KSEG1 uncached MMIO access, UART register headers, SoC revision IDs. Integration: reused by early boot and by compressed zboot via `uart-ath79.c`. Risks/study notes: pure polling loops can hang on bad hardware config; AR934x path has a `TODO` in GPIO enable handling; unknown SoCs silently fall back to dummy output.

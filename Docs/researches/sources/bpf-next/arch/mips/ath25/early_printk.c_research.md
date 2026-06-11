# Research: sources/bpf-next/arch/mips/ath25/early_printk.c

Source group: `group-000767-59a67cc5fc3a`
Grouped report: `Docs/researches/groups/group-000767-59a67cc5fc3a_research.md`

## `sources/bpf-next/arch/mips/ath25/early_printk.c`
Purpose: extremely early UART output for ATH25 before the regular serial driver is up.

Important symbols/configuration: `prom_putchar()` lazily chooses `AR2315_UART0_BASE` or `AR5312_UART0_BASE` by backend, then polls `UART_LSR_THRE` and writes `UART_TX` with 32-bit MMIO accesses.

Dependencies: UART register definitions, `is_ar2315()`, and KSEG1 uncached MMIO.

Integration role: optional `CONFIG_EARLY_PRINTK` path used during very early boot/debug.

Risks: busy-wait only, no timeout; assumes 32-bit spaced UART register layout for both SoC families.

Study notes: tiny but important when debugging board bring-up before interrupts/clocks are fully configured.

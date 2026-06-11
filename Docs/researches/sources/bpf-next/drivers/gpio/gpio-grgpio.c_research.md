# Research: sources/bpf-next/drivers/gpio/gpio-grgpio.c

Source group: `group-001309-1b51469e10ad`
Grouped report: `Docs/researches/groups/group-001309-1b51469e10ad_research.md`

## `sources/bpf-next/drivers/gpio/gpio-grgpio.c`
Aeroflex Gaisler GRGPIO driver using `gpio_generic_chip`, big-endian MMIO, and a custom irqdomain that maps GPIO lines onto one or more underlying core IRQs defined by DT `irqmap`. `grgpio_priv` maintains software `imask` plus two IRQ metadata arrays: `uirqs[]` for real parent IRQs and `lirqs[]` for line-to-parent mapping; parent IRQs are requested lazily when the first mapping is created. Risk/study: the visible IRQ handler dispatches based on software mapping and mask without reading a per-line pending register, so understanding the underlying core’s IRQ behavior is essential.

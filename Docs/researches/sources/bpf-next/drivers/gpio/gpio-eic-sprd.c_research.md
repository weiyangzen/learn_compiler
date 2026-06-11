# Research: sources/bpf-next/drivers/gpio/gpio-eic-sprd.c

Source group: `group-001309-1b51469e10ad`
Grouped report: `Docs/researches/groups/group-001309-1b51469e10ad_research.md`

## `sources/bpf-next/drivers/gpio/gpio-eic-sprd.c`
Spreadtrum external interrupt controller driver exposing input-only GPIO-like lines for four hardware subtypes: debounce, latch, async, and sync EIC. `sprd_eic` combines a `gpio_chip` with subtype-specific register programming and a `gpio_irq_chip`; debounce/latch types emulate edge detection by flipping level polarity, while async/sync use explicit edge/level registers. Integration is unusual because all submodules share one global atomic notifier chain and one chained parent IRQ fan-out, so study concurrency/global-instance behavior and the subtype-specific trigger limitations carefully.

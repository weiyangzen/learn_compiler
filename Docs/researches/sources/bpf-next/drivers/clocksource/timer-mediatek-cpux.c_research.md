# Research: sources/bpf-next/drivers/clocksource/timer-mediatek-cpux.c

Source group: `group-001198-302d1c4350a1`
Grouped report: `Docs/researches/groups/group-001198-302d1c4350a1_research.md`

## `sources/bpf-next/drivers/clocksource/timer-mediatek-cpux.c`
Implements MediaTek CPUX GPT as a clockevent-only wrapper around MCUSYS index/data registers. Important symbols are `mtk_cpux_readl()/writel()`, `mtk_cpux_set_irq()`, the static `timer_of to`, and `mtk_cpux_init()` which forces a DIV2 setting to achieve 13 MHz from a 26 MHz input; it depends on `timer-of.h` but intentionally omits `TIMER_OF_IRQ` because the architectural timer PPIs are expected to consume the counter. Integration role: this driver mainly enables/configures the shared timer hardware and masks/unmasks CPU IRQ routing. Risks/study notes: rating is low, there is no actual interrupt handler in this file, warnings indicate bad DT clock rates can lead to unstable systems, and disabling the timer is intentionally avoided because firmware may rely on it.

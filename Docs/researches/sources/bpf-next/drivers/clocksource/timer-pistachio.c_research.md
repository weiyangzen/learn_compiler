# Research: sources/bpf-next/drivers/clocksource/timer-pistachio.c

Source group: `group-001198-302d1c4350a1`
Grouped report: `Docs/researches/groups/group-001198-302d1c4350a1_research.md`

## `sources/bpf-next/drivers/clocksource/timer-pistachio.c`
Implements a Pistachio general-purpose timer clocksource only, with support for a fast clock selected through a syscon regmap. Important symbols are `struct pistachio_clocksource`, `gpt_readl()/writel()`, `pistachio_clocksource_read_cycles()`, `pistachio_clksrc_enable()/disable()`, and the syscon-controlled `PERIP_TIMER_CONTROL`; dependencies are OF MMIO/clock lookups, `syscon_regmap_lookup_by_phandle()`, regmap, and sched_clock. Integration role: timer 0 becomes a continuous down-counter-based clocksource with suspend-nonstop semantics. Risks/study notes: no clockevent path exists, the read sequence requires reading overflow then counter under a raw spinlock, and several clock enables and regmap writes must succeed before registration.

# Research: sources/bpf-next/drivers/clocksource/clps711x-timer.c

Source group: `group-001196-e48083d682e5`
Grouped report: `Docs/researches/groups/group-001196-e48083d682e5_research.md`

## `sources/bpf-next/drivers/clocksource/clps711x-timer.c`
- Purpose/integration: CLPS711X timer driver with two roles selected by DT alias id: one instance becomes the clocksource, another becomes the periodic clockevent.
- Key points/risks/study notes: `clps711x_clksrc_init()` publishes a 16-bit down-counter with sched_clock, `_clps711x_clkevt_init()` programs a prescaler and registers a periodic event source. The visible risk is lifetime management: `clps711x_timer_init()` unmaps `base` unconditionally before return, even though the clocksource path stores it in global `tcd`.

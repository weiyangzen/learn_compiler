# Research: sources/bpf-next/drivers/clocksource/timer-armada-370-xp.c

Source group: `group-001197-e3ac64099124`
Grouped report: `Docs/researches/groups/group-001197-e3ac64099124_research.md`

## `sources/bpf-next/drivers/clocksource/timer-armada-370-xp.c`
- Purpose: Marvell Armada 370/375/XP timer driver using global timer 0 as clocksource/sched_clock and a local timer 0 per CPU as periodic/oneshot clockevent.
- Important symbols: `armada_370_xp_clkevt_next_event()`, `armada_370_xp_timer_starting_cpu()`, `armada_370_xp_timer_common_init()`, `armada_370_xp_read_sched_clock()`, `armada_370_xp_timer_syscore_ops`.
- Dependencies/configuration: two MMIO ranges from DT (global + local), a fixed or divided functional clock depending on SoC, percpu IRQ, CPU hotplug, `clocksource_mmio_init(...readl_down)`, and syscore suspend/resume save/restore.
- Integration role: SoC-specific init functions choose the correct clock source and whether the 25 MHz fixed-timer mode is usable, then delegate to the common init that registers the clocksource, sched_clock, delay timer, and per-CPU clockevents.
- Risks: semantics differ between Armada 370/375/XP; when no fixed clock exists the driver uses the coherency-fabric clock divided by `TIMER_DIVIDER`, which is explicitly less stable for cpufreq-sensitive systems.
- Study notes: local timer interrupts are acknowledged through `LCL_TIMER_EVENTS_STATUS`; global clocksource uses an always-reloading down-counter. The syscore hooks only preserve timer 0 control state.

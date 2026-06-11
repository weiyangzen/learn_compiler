# Research: sources/bpf-next/drivers/clocksource/mips-gic-timer.c

Source group: `group-001197-e3ac64099124`
Grouped report: `Docs/researches/groups/group-001197-e3ac64099124_research.md`

## `sources/bpf-next/drivers/clocksource/mips-gic-timer.c`
- Purpose: MIPS GIC timer support providing a clocksource, per-CPU one-shot clockevents, and optionally sched_clock when frequency stability guarantees hold.
- Important symbols: `gic_read_count_*()`, `gic_next_event()`, `gic_compare_interrupt()`, `gic_clockevent_init()`, `__gic_clocksource_init()`, `gic_clocksource_of_init()`, `gic_clocksource_unstable()`.
- Dependencies/configuration: depends on MIPS CPS/CM/GIC helpers from `asm/mips-cps.h`, DT clock + IRQ, percpu IRQs, CPU hotplug, and an optional clk notifier for rate changes.
- Integration role: DT init validates presence of a GIC parent, acquires a reference clock or `clock-frequency`, registers a GIC-backed clocksource, then installs per-CPU compare interrupts as one-shot clockevents. For multicluster systems it switches to redirected counter reads and disables VDSO GIC mode.
- Risks: stability is conditional; a post-rate-change notifier can mark the clocksource unstable. Ratings are adjusted heuristically based on `gic_frequency` and CPU-frequency support. Cross-CPU event programming uses remote VP compare registers and can return `-ETIME`.
- Study notes: counter width is derived from `GIC_CONFIG_COUNTBITS`; 64-bit capable hardware uses direct 64-bit reads, otherwise double-sampled 2x32-bit reads. `sched_clock_register()` is deliberately gated by stability and single-cluster constraints.

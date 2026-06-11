# Research: sources/bpf-next/drivers/clocksource/timer-meson6.c

Source group: `group-001198-302d1c4350a1`
Grouped report: `Docs/researches/groups/group-001198-302d1c4350a1_research.md`

## `sources/bpf-next/drivers/clocksource/timer-meson6.c`
Implements Amlogic Meson6 ISA timers, using timer E as a 1 MHz clocksource/sched_clock/delay source and timer A as the clockevent device. Important symbols are the MUX bitfield macros, `meson6_clkevt_time_*()` helpers, `meson6_clockevent`, and `meson6_timer_init()`; dependencies are OF IRQ/MMIO, optional ARM delay registration, and clocksource MMIO support. Integration role: the driver programs timer E and timer A to 1 microsecond granularity via the MUX register, then registers standard timekeeping interfaces. Risks/study notes: global `timer_base` and static devices make this singleton-only, IRQ handling does not visibly ack anything so hardware semantics rely on timer mode, and timer A periodic mode is hardcoded in microseconds rather than derived from a real input clock.

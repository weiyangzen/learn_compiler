# Research: sources/bpf-next/drivers/clocksource/timer-keystone.c

Source group: `group-001198-302d1c4350a1`
Grouped report: `Docs/researches/groups/group-001198-302d1c4350a1_research.md`

## `sources/bpf-next/drivers/clocksource/timer-keystone.c`
Implements a TI Keystone 64-bit timer as a broadcast clockevent only. Important items are the 64-bit period/counter programming in `keystone_timer_config()`, explicit `__iowmb()` barriers, `keystone_set_next_event()`, `keystone_set_periodic()`, and `keystone_timer_init()`; dependencies are OF clock/IRQ/MMIO and the clockevents core. Integration role: the driver resets the timer block, enables interrupts, and exposes a periodic/oneshot event device named `"timer-keystone"`. Risks/study notes: no clocksource/sched_clock path, static global `timer` enforces singleton usage, `set_state_oneshot` reuses shutdown semantics rather than a dedicated arming mode, and correctness depends on the documented write-order/barrier requirements.

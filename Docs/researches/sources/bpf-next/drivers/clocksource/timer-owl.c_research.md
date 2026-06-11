# Research: sources/bpf-next/drivers/clocksource/timer-owl.c

Source group: `group-001198-302d1c4350a1`
Grouped report: `Docs/researches/groups/group-001198-302d1c4350a1_research.md`

## `sources/bpf-next/drivers/clocksource/timer-owl.c`
Supports Actions Semi Owl timers with one sub-timer as clocksource and another as oneshot clockevent. Key pieces are `owl_timer_reset()`, `owl_timer_set_enabled()`, `owl_timer_set_next_event()`, `owl_timer1_interrupt()`, and `owl_timer_init()`; dependencies are OF clocks/IRQs/MMIO and clocksource MMIO registration. Integration role: one channel free-runs for sched_clock/clocksource, the other is reset and armed per event with a dynamic IRQ-capable clockevent. Risks/study notes: no periodic mode is provided, `tick_resume` is a no-op, and the code reads the clock rate but never explicitly enables the clock in this file.

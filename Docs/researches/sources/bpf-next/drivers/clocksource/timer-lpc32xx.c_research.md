# Research: sources/bpf-next/drivers/clocksource/timer-lpc32xx.c

Source group: `group-001198-302d1c4350a1`
Grouped report: `Docs/researches/groups/group-001198-302d1c4350a1_research.md`

## `sources/bpf-next/drivers/clocksource/timer-lpc32xx.c`
Supports NXP LPC32xx/18xx/43xx timers by treating separate DT instances as either one clocksource or one clockevent. Important symbols are `lpc32xx_clocksource_init()`, `lpc32xx_clockevent_init()`, `lpc32xx_timer_init()`, `struct lpc32xx_clock_event_ddata`, and the free-running `TC` register path for clocksource/sched_clock/delay; dependencies are OF clock/MMIO/IRQ helpers and generic time registration. Integration role: the first successful node becomes the clocksource, the next becomes the event source, enforced by static `has_clocksource/has_clockevent`. Risks/study notes: probing order matters, cleanup is manual and partial, and the dual-use-of-compatible design assumes DT supplies distinct instances rather than one multi-channel allocation policy.

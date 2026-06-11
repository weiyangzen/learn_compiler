# Research: sources/bpf-next/drivers/clocksource/timer-integrator-ap.c

Source group: `group-001198-302d1c4350a1`
Grouped report: `Docs/researches/groups/group-001198-302d1c4350a1_research.md`

## `sources/bpf-next/drivers/clocksource/timer-integrator-ap.c`
Provides Integrator/AP SP804-style timer support, splitting one aliased timer node into clocksource or clockevent depending on DT alias properties. Core symbols are `integrator_clocksource_init()`, `integrator_clockevent_init()`, the `integrator_clockevent` device, and alias lookup against `of_aliases` keys `"arm,timer-primary"` and `"arm,timer-secondary"`; it depends on `timer-sp.h`, OF alias/IRQ/clock helpers, and generic time APIs. Integration role: primary timer without IRQ becomes clocksource/sched_clock, secondary timer becomes the event source. Risks/study notes: alias-based identity is unusual and fragile, globals (`sched_clk_base`, `clkevt_base`, `timer_reload`) mean shared singleton state, and there is little cleanup for early-return error paths.

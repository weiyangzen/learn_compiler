# Research: sources/bpf-next/drivers/clocksource/timer-orion.c

Source group: `group-001198-302d1c4350a1`
Grouped report: `Docs/researches/groups/group-001198-302d1c4350a1_research.md`

## `sources/bpf-next/drivers/clocksource/timer-orion.c`
Implements Marvell Orion timers with timer0 as free-running down-counting clocksource and timer1 as clockevent. Important symbols are `orion_read_timer()`, `orion_clkevt_next_event()`, `orion_clkevt_set_periodic()`, `ticks_per_jiffy`, and `orion_timer_init()`; dependencies include OF clock/MMIO/IRQ access, `atomic_io_modify()`, delay timer registration, and down-counting clocksource MMIO helpers. Integration role: shared timer registers are also used by the watchdog, but this file only sets up Linux timekeeping. Risks/study notes: global `timer_base`/`ticks_per_jiffy` are singleton-only, timer1 oneshot reuses shutdown as the state setter, and no cleanup occurs on post-registration failures.

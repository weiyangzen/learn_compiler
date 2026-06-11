# Research: sources/bpf-next/drivers/clocksource/timer-rda.c

Source group: `group-001198-302d1c4350a1`
Grouped report: `Docs/researches/groups/group-001198-302d1c4350a1_research.md`

## `sources/bpf-next/drivers/clocksource/timer-rda.c`
Implements RDA8810PL timers with OSTIMER for clockevents and HWTIMER for a 64-bit clocksource/sched_clock. Important symbols are `rda_ostimer_start()/stop()`, the static `timer_of rda_ostimer_of`, `rda_hwtimer_clocksource_read()`, and `rda_timer_init()`; dependencies are `timer-of.h`, named base/IRQ lookup, and clocksource registration at a fixed 2 MHz rate. Integration role: one block services both roles, with HWTIMER exposed only as a read-only continuous source and OSTIMER offering periodic or one-shot interrupts. Risks/study notes: the source rate is hardcoded rather than clock-derived, clockevent periodic cycles are computed from `evt->mult/shift`, and only the event side uses `timer_of_init()` resources.

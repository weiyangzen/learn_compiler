# Research: sources/bpf-next/drivers/clocksource/timer-ixp4xx.c

Source group: `group-001198-302d1c4350a1`
Grouped report: `Docs/researches/groups/group-001198-302d1c4350a1_research.md`

## `sources/bpf-next/drivers/clocksource/timer-ixp4xx.c`
Implements Intel IXP4xx timer support using one timestamp counter as clocksource/sched_clock and timer1 as clockevent, then later registers a watchdog platform device. Key symbols are `struct ixp4xx_timer`, `ixp4xx_timer_register()`, `ixp4xx_set_next_event()`, `ixp4xx_timer_interrupt()`, and the platform-driver/probe pair; it depends on OF MMIO/IRQ parsing, raw MMIO accessors, delay timer support, and `builtin_platform_driver()`. Integration role: early `TIMER_OF_DECLARE()` starts the timer block, while platform probe passes the shared base to `"ixp4xx-watchdog"`. Risks/study notes: hardcoded 66.666 MHz clock, singleton `local_ixp4xx_timer`, no full unwind on IRQ request failure after allocation, and manual raw register usage instead of helper abstractions.

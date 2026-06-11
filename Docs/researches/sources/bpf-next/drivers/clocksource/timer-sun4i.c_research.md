# Research: sources/bpf-next/drivers/clocksource/timer-sun4i.c

Source group: `group-001198-302d1c4350a1`
Grouped report: `Docs/researches/groups/group-001198-302d1c4350a1_research.md`

## `sources/bpf-next/drivers/clocksource/timer-sun4i.c`
Implements Allwinner A10/A23/V3s/F1C100S timers with timer1 as a free-running clocksource and timer0 as clockevent. Important symbols are the `sun4i_clkevt_sync()` delay-after-disable logic, `sun4i_clkevt_next_event()` subtracting `TIMER_SYNC_TICKS`, the static `timer_of to`, and optional `sched_clock_register()` gated by machine compatibility; dependencies are `timer-of.h`, OF clocks/MMIO/IRQs, and down-counting clocksource registration. Integration role: one timer is kept running solely to provide synchronization timing for safely stopping/starting the event timer. Risks/study notes: sync compensation is hardware-timing-sensitive, only certain older SoCs use this driver as sched_clock because newer ones have a better architectural source, and the driver depends on a fixed oscillator clock-source selection.

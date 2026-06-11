# Research: sources/bpf-next/drivers/clocksource/timer-sprd.c

Source group: `group-001198-302d1c4350a1`
Grouped report: `Docs/researches/groups/group-001198-302d1c4350a1_research.md`

## `sources/bpf-next/drivers/clocksource/timer-sprd.c`
Implements Spreadtrum timers with one `timer_of` instance for periodic/oneshot clockevents and another for a suspend-nonstop 64-bit clocksource. Important symbols are the timer load/value/control/int register definitions, `sprd_timer_enable()/disable()`, `sprd_timer_interrupt()`, `suspend_clocksource`, and the two `TIMER_OF_DECLARE()` entries; dependencies are `timer-of.h` and 64-bit shadow-value reads for the suspend timer. Integration role: the regular timer node supplies dynamic IRQ events, while the persistent timer node supplies a separate always-on clocksource for suspend timekeeping. Risks/study notes: no sched_clock registration is present, the regular event path never explicitly enables interrupt on each arm beyond a one-time `sprd_timer_enable_interrupt()`, and the suspend timer assumes 64-bit period mode is available.

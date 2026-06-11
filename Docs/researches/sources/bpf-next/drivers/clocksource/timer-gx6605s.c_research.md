# Research: sources/bpf-next/drivers/clocksource/timer-gx6605s.c

Source group: `group-001197-e3ac64099124`
Grouped report: `Docs/researches/groups/group-001197-e3ac64099124_research.md`

## `sources/bpf-next/drivers/clocksource/timer-gx6605s.c`
- Purpose: GX6605S timer-of driver using one timer half as oneshot clockevent and another fixed-offset half as up-counting clocksource/sched_clock.
- Important symbols: `gx6605s_timer_interrupt()`, `gx6605s_timer_set_oneshot()`, `gx6605s_timer_set_next_event()`, `gx6605s_clkevt_init()`, `gx6605s_clksrc_init()`, static `struct timer_of to`.
- Dependencies/configuration: built on `timer-of`, with base/IRQ/clock acquired through helper flags. The clocksource sits at `CLKSRC_OFFSET` relative to the event timer block.
- Integration role: `gx6605s_timer_init()` initializes the timer-of state, configures the first timer as a dynamic-IRQ oneshot clockevent, then configures the second as a 32-bit count-up clocksource and sched_clock.
- Risks: event timeout is implemented by loading `ULONG_MAX - delta` because hardware interrupts on overflow, so correctness depends on that counter model. The clocksource and event halves are assumed identical except for fixed offsets.
- Study notes: the event handler clears status and zeroes `TIMER_INI` before invoking the handler. Clocksource init explicitly resets, enables, and starts the source timer with zero divider and zero initial value.

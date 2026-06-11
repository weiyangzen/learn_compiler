# Research: sources/bpf-next/drivers/clocksource/timer-of.h

Source group: `group-001198-302d1c4350a1`
Grouped report: `Docs/researches/groups/group-001198-302d1c4350a1_research.md`

## `sources/bpf-next/drivers/clocksource/timer-of.h`
Header defining the lightweight `timer_of` abstraction shared by many timer drivers here. Important items are the `TIMER_OF_BASE/CLOCK/IRQ` flags, small resource wrapper structs (`of_timer_irq`, `of_timer_base`, `of_timer_clk`), `struct timer_of`, and convenience accessors like `timer_of_base()` and `timer_of_rate()`. Integration role: drivers embed this instead of open-coding OF resource handling, typically pairing it with a single `clock_event_device`. Study notes: `timer_of` itself does not model a clocksource, private per-driver state hangs off `private_data`, and the helpers assume a one-`clkevt` layout.

# Research: sources/bpf-next/drivers/clocksource/timer-stm32.c

Source group: `group-001198-302d1c4350a1`
Grouped report: `Docs/researches/groups/group-001198-302d1c4350a1_research.md`

## `sources/bpf-next/drivers/clocksource/timer-stm32.c`
General STM32 timer driver that auto-detects 16-bit vs 32-bit width and registers both clocksource and clockevent from one timer block. Important symbols are `struct stm32_timer_private`, width/prescaler helpers, `stm32_clocksource_init()`, `stm32_clockevent_init()`, and `stm32_timer_init()` with optional reset control; dependencies are `timer-of.h`, OF reset/clock/IRQ helpers, sched_clock, and delay timer APIs. Integration role: 32-bit timers are preferred for sched_clock/delay, while all supported timers can become clocksource and clockevent providers with adjusted prescalers. Risks/study notes: `clockevents_config_and_register()` uses `(1 << bits) - 1`, which is suspect for 32-bit `bits`; drivers allocate `private_data` separately from `timer_of`; and periodic mode re-arms via compare events rather than dedicated auto-reload event hardware.

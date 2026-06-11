# Research: sources/bpf-next/drivers/clocksource/timer-realtek.c

Source group: `group-001198-302d1c4350a1`
Grouped report: `Docs/researches/groups/group-001198-302d1c4350a1_research.md`

## `sources/bpf-next/drivers/clocksource/timer-realtek.c`
Adds a Realtek 64-bit system timer as a one-shot clockevent only. Important symbols are `rtk_ts64_read()`, compare register programming via `rtk_cmp_value_write()` and `rtk_cmp_en_write()`, the static `timer_of rtk_timer_to`, and `rtk_systimer_init()`; dependencies are `timer-of.h`, IRQ registration, and a fixed 1 MHz rate constant. Integration role: Linux programs a compare timestamp relative to the current 64-bit counter and services match interrupts. Risks/study notes: no clocksource/sched_clock path exists despite the 64-bit counter, rate/min-delta are hardcoded, and the hardware write-enable/enable sequencing in `TS_CMP_CTRL_OFST` is specific and worth validating against the datasheet.

# Research: sources/bpf-next/drivers/clocksource/timer-npcm7xx.c

Source group: `group-001198-302d1c4350a1`
Grouped report: `Docs/researches/groups/group-001198-302d1c4350a1_research.md`

## `sources/bpf-next/drivers/clocksource/timer-npcm7xx.c`
Implements Nuvoton timer0 as clockevent and timer1 as clocksource within a shared block. Key items are the TCSR/TICR/TDR register macros, `npcm7xx_clockevents_init()`, `npcm7xx_clocksource_init()`, `npcm7xx_clockevent_set_next_event()`, and the shared static `timer_of npcm7xx_to`; dependencies are `timer-of.h`, a second optional clock for timer1, and down-counting clocksource MMIO registration. Integration role: timer1 is started as a periodic free-running downcounter for timekeeping, while timer0 provides periodic/oneshot events. Risks/study notes: source rate is manually divided by `PRESCALE + 1`, the code checks `if (clk)` before `IS_ERR()` which is a bit awkward, and there is no sched_clock registration.

# Research: sources/bpf-next/drivers/clocksource/timer-milbeaut.c

Source group: `group-001198-302d1c4350a1`
Grouped report: `Docs/researches/groups/group-001198-302d1c4350a1_research.md`

## `sources/bpf-next/drivers/clocksource/timer-milbeaut.c`
Implements a Socionext Milbeaut dual-channel timer with one channel as down-counting clocksource and the other as clockevent. Important symbols are the per-channel offset macros, `mlb_config_clock_source()`, `mlb_clkevt_next_event()`, `mlb_timer_interrupt()`, and the shared `timer_of to`; dependencies are `timer-of.h`, sched_clock, and standard clocksource/event registration. Integration role: source channel 1 is configured as free-running reload-down counter and event channel 0 generates oneshot or periodic interrupts. Risks/study notes: event device advertises only oneshot features but still provides `set_state_periodic`, effective clock rate is divided by `MLB_TMR_DIV_CNT` for the source path, and static global state again assumes a single instance.

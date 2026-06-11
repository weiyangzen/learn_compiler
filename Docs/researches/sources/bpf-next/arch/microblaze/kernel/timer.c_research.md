# Research: sources/bpf-next/arch/microblaze/kernel/timer.c

Source group: `group-000765-5678e6f48dc8`
Grouped report: `Docs/researches/groups/group-000765-5678e6f48dc8_research.md`

## `sources/bpf-next/arch/microblaze/kernel/timer.c`
Xilinx timer driver used as clockevent, clocksource, sched_clock, and timecounter. It probes endian mode, requires a two-timer hardware block, sets up periodic/oneshot timer0 for events and free-running timer1 for timekeeping, and integrates through `TIMER_OF_DECLARE`; risks are hardware assumptions (`xlnx,one-timer-only` must be false), endian autodetect heuristics, and fallback to CPU clock when timer clocks are absent.

# Research: sources/bpf-next/kernel/time/tick-legacy.c

Source group: `group-003939-540ffe92977e`
Grouped report: `Docs/researches/groups/group-003939-540ffe92977e_research.md`

## `sources/bpf-next/kernel/time/tick-legacy.c`
- Purpose: fallback timer-tick entry point for architectures not using generic clockevents.
- Important symbols/config: single exported function `legacy_timer_tick(unsigned long ticks)`.
- Dependencies: jiffies/timekeeping (`do_timer`, `update_wall_time`), scheduler accounting (`update_process_times`), profiling (`profile_tick`), IRQ register inspection.
- Integration role: minimal legacy bridge that advances timekeeping and process accounting without the generic tick device framework.
- Risks: limited feature set by design; all callers must ensure interrupts are disabled and pass correct elapsed-tick counts.
- Study notes: useful baseline for comparing against the much richer generic tick path in `tick-common.c` and `tick-sched.c`.

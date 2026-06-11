# Research: sources/bpf-next/kernel/time/tick-oneshot.c

Source group: `group-003939-540ffe92977e`
Grouped report: `Docs/researches/groups/group-003939-540ffe92977e_research.md`

## `sources/bpf-next/kernel/time/tick-oneshot.c`
- Purpose: handles switching local clockevent devices into oneshot mode and programming per-CPU next-event deadlines.
- Important symbols/config: `tick_program_event()`, `tick_resume_oneshot()`, `tick_setup_oneshot()`, `tick_switch_to_oneshot()`, `tick_oneshot_mode_active()`, `tick_init_highres()` under `CONFIG_HIGH_RES_TIMERS`.
- Dependencies: per-CPU `tick_cpu_device`, clockevents state machine, broadcast switch helper `tick_broadcast_switch_to_oneshot()`, high-res handler `hrtimer_interrupt`.
- Integration role: narrow layer between generic tick core and hardware clockevents when the system moves from periodic ticking to oneshot/highres/nohz operation.
- Risks: `KTIME_MAX` and `CLOCK_EVT_STATE_ONESHOT_STOPPED` have special semantics; callers must distinguish “device absent/unusable” from normal reprogramming failure. Switching to oneshot updates both local and broadcast state.
- Study notes: this file is intentionally small; it becomes clearer after reading how `tick-common.c` chooses modes and how `tick-sched.c` drives future deadlines.

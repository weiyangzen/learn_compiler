# Research: sources/bpf-next/kernel/sched/clock.c

Source group: `group-003931-4d93e9280370`
Grouped report: `Docs/researches/groups/group-003931-4d93e9280370_research.md`

## `sources/bpf-next/kernel/sched/clock.c`
- Purpose: scheduler clock implementation, including the default weak `sched_clock()`, a stable fast path, and an unstable-clock fallback that combines GTOD with raw sched-clock deltas.
- Important symbols: `sched_clock_running` and `__sched_clock_stable` static keys gate behavior; per-CPU `struct sched_clock_data` tracks raw/gtod/filtered clocks; `local_clock()`, `sched_clock_cpu()`, `sched_clock_tick()`, and idle sleep/wakeup hooks are the main public interfaces.
- Configuration and dependencies: `CONFIG_HAVE_UNSTABLE_SCHED_CLOCK` enables the offset/filtering machinery, stable/unstable transitions, and workqueue fallback when the clocksource is discovered broken after boot.
- Integration role: provides scheduler-facing timekeeping with bounded drift and monotonicity guarantees per CPU, plus update hooks for tick, idle, and watchdog paths.
- Risks and study notes: the file explicitly warns that comparing `cpu_clock(i)` across CPUs can go backwards; the unstable path is subtle, with offset rebasing, wrap-aware min/max helpers, and special 32-bit atomic-read logic in `sched_clock_remote()`.

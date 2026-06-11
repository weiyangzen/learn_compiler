# Research: sources/bpf-next/kernel/time/timekeeping_internal.h

Source group: `group-003940-4df7f1fc366c`
Grouped report: `Docs/researches/groups/group-003940-4df7f1fc366c_research.md`

## `sources/bpf-next/kernel/time/timekeeping_internal.h`
- Purpose: private helper header for timekeeping internals and debug hooks.
- Important symbols: `clocksource_delta()` overflow/backwards-motion clamp, debug declarations/stubs for `timekeeping_mg_floor_swaps` and `tk_debug_account_sleep_time()`, lock serialization helpers, `ktime_get_ntp_seconds()`.
- Configuration: `CONFIG_DEBUG_FS` selects real per-CPU accounting declarations versus no-op stubs.
- Dependencies: `clocksource.h`, `spinlock.h`, `time.h`.
- Integration role: shared low-level utilities between `timekeeping.c` and `timekeeping_debug.c`.
- Risks: `clocksource_delta()` silently returns `0` when delta exceeds `max_delta`; callers must treat that as a safety clamp, not a real absence of elapsed time.
- Study notes: this header is small but central to the “don’t go backwards” policy in time accumulation.

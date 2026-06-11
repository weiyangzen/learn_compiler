# Research: sources/bpf-next/kernel/time/timekeeping_debug.c

Source group: `group-003940-4df7f1fc366c`
Grouped report: `Docs/researches/groups/group-003940-4df7f1fc366c_research.md`

## `sources/bpf-next/kernel/time/timekeeping_debug.c`
- Purpose: debugfs and per-CPU accounting support for suspend-time histograms and multigrain floor swap counts.
- Important symbols: per-CPU `timekeeping_mg_floor_swaps`, `sleep_time_bin[]`, `tk_debug_account_sleep_time()`, `timekeeping_get_mg_floor_swaps()`, debugfs show/init helpers.
- Configuration: meaningful only with `CONFIG_DEBUG_FS`; paired inline stubs live in `timekeeping_internal.h`.
- Dependencies: `debugfs`, `seq_file`, PM debug logging, and callers in `timekeeping.c` that record sleep intervals or increment mg-floor swaps.
- Integration role: optional observability layer, not part of timing logic. It exposes `/sys/kernel/debug/sleep_time`-style data through `debugfs_create_file("sleep_time", ...)`.
- Risks: histogram bins are coarse powers-of-two by seconds; counts are plain globals/per-CPU sums without extra locking, acceptable for debug but not precise telemetry.
- Study notes: `fls(t->tv_sec)` chooses the bin, capped to `NUM_BINS - 1`; negative or invalid durations are filtered before this layer by `__timekeeping_inject_sleeptime()`.

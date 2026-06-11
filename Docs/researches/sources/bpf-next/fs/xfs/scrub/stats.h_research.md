# Research: sources/bpf-next/fs/xfs/scrub/stats.h

Source group: `group-003698-f1dec44936f8`
Grouped report: `Docs/researches/groups/group-003698-f1dec44936f8_research.md`

## `sources/bpf-next/fs/xfs/scrub/stats.h`
- Purpose: config-gated public API for scrub timing/stat accumulation.
- Important symbols: `struct xchk_stats_run` carries scrub/repair elapsed time, retry count, and repair outcome bits; `xchk_stats_now` / `xchk_stats_elapsed_ns` are inline timers when stats are enabled.
- Dependencies: `CONFIG_XFS_ONLINE_SCRUB_STATS` controls whether this becomes a real API or pure no-op macros.
- Integration role: lets the scrub core record timing without hard-wiring the feature into all builds.
- Risks: disabled-build macros erase behavior entirely, so code must not depend on side effects from these helpers.
- Study notes: `xchk_stats_elapsed_ns` forces a minimum of 1ns when the clock granularity is too low, so exported timing data never reports an instantaneous zero-length operation.

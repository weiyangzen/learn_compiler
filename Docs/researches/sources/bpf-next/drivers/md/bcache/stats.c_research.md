# Research: sources/bpf-next/drivers/md/bcache/stats.c

Source group: `group-002074-5ca776459a95`
Grouped report: `Docs/researches/groups/group-002074-5ca776459a95_research.md`

## `sources/bpf-next/drivers/md/bcache/stats.c`
Purpose: cache hit/miss/bypass accounting and sysfs exposure with rolling averages.
Important symbols/configuration: kobject-backed `cache_stats`; periodic EWMA rescaling via `scale_accounting()`; exported helpers `bch_mark_cache_accounting()`, `bch_mark_cache_miss_collision()`, `bch_mark_sectors_bypassed()`.
Dependencies/integration: request path updates collectors; sysfs wiring depends on macros from `sysfs.h`; timer/closure lifetime ties stats teardown to cache-set shutdown.
Risks: counters are stored left-shifted by 16 and periodically rescaled, so consumers must read through the provided sysfs formatting rather than assuming raw units.
Study notes: totals and rolling windows are updated by draining atomics into four snapshots on each timer tick, not on every I/O completion.

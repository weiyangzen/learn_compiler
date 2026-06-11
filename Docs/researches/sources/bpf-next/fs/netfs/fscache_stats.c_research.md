# Research: sources/bpf-next/fs/netfs/fscache_stats.c

Source group: `group-003607-cb97dff5f543`
Grouped report: `Docs/researches/groups/group-003607-cb97dff5f543_research.md`

## `sources/bpf-next/fs/netfs/fscache_stats.c`
Purpose: declares FS-Cache global stats counters and formats them for procfs. Important symbols: many `atomic_t` counters for volumes/cookies/LRU/acquires/invalidates/updates/relinquishes/resizes/IO failures, plus `fscache_stats_show()`. Dependencies/integration: used through inline `fscache_stat()` helpers from `internal.h`; `netfs` stats output appends this report. Study note: this file defines the subsystem’s operational vocabulary and is useful for mapping code paths to counters.

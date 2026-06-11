# Research: sources/bpf-next/fs/netfs/stats.c

Source group: `group-003607-cb97dff5f543`
Grouped report: `Docs/researches/groups/group-003607-cb97dff5f543_research.md`

## `sources/bpf-next/fs/netfs/stats.c`
Purpose: defines netfs statistics counters and emits the combined netfs + fscache stats proc report. Important symbols: all `netfs_n_*` atomics and `netfs_stats_show()`, which appends `fscache_stats_show(m)`. Dependencies/integration: counters are incremented throughout request, read, write, retry, and folioq code; output ends with FS-Cache stats, making this the top-level `/proc/fs/netfs/stats` formatter. Study note: useful for correlating subsystem behavior with live runtime metrics.

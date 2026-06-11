# Research: sources/bpf-next/net/rds/ib_stats.c

Source group: `group-004124-c9965fcd0a1f`
Grouped report: `Docs/researches/groups/group-004124-c9965fcd0a1f_research.md`

## `sources/bpf-next/net/rds/ib_stats.c`
- Purpose: per-CPU statistics storage and export for IB transport counters.
- Important symbols: `DEFINE_PER_CPU_SHARED_ALIGNED(struct rds_ib_statistics, rds_ib_stats)`, `rds_ib_stat_names[]`, `rds_ib_stats_info_copy`.
- Dependencies/integration/risks: consumed through generic info reporting (`rds_stats_info_copy`); ordering of `rds_ib_stat_names` must match the `struct rds_ib_statistics` layout from `ib.h`, so ABI-like drift here would silently mislabel counters.

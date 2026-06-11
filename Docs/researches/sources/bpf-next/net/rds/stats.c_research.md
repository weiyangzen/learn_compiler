# Research: sources/bpf-next/net/rds/stats.c

Source group: `group-004125-84f57a6f8c5a`
Grouped report: `Docs/researches/groups/group-004125-84f57a6f8c5a_research.md`

## `sources/bpf-next/net/rds/stats.c`
- Purpose: defines global per-CPU RDS statistics storage and exposes a snapshot formatter for the RDS info interface.
- Important symbols/configuration: `DEFINE_PER_CPU_SHARED_ALIGNED(struct rds_statistics, rds_stats)` exports counters; `rds_stat_names[]` is the ABI-facing name order; `rds_stats_info()` aggregates all CPUs and appends transport-specific stats via `rds_trans_stats_info_copy()`.
- Dependencies: relies on `rds_info_*` iterator/registration helpers and on transport modules supplying `stats_info_copy`.
- Integration role: common stats root for the RDS subsystem; user-visible tooling gets both generic and transport counters from here.
- Risks: name order and struct layout must stay in sync with `struct rds_statistics`; short user buffers suppress copying of generic counters but still report sizing.
- Study notes: `rds_stats_info_copy()` is the reusable formatter also used by transport-specific stats code.

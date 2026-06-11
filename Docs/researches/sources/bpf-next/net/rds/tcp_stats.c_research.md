# Research: sources/bpf-next/net/rds/tcp_stats.c

Source group: `group-004125-84f57a6f8c5a`
Grouped report: `Docs/researches/groups/group-004125-84f57a6f8c5a_research.md`

## `sources/bpf-next/net/rds/tcp_stats.c`
- Purpose: defines TCP transport per-CPU stats storage and export logic.
- Important symbols/configuration: `DEFINE_PER_CPU(struct rds_tcp_statistics, rds_tcp_stats)`; exported stat name order in `rds_tcp_stat_names[]`; `rds_tcp_stats_info_copy()` aggregates and formats counters if caller-provided space is sufficient.
- Dependencies: reuses generic `rds_stats_info_copy()` from `stats.c`.
- Integration role: plugged into `rds_tcp_transport.stats_info_copy` and then surfaced by the generic stats walker.
- Risks: exported count is always the full name array length even if copying is skipped due to insufficient `avail`.
- Study notes: only five counters are visible here, so transport-specific observability is intentionally narrow.

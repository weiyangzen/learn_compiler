# Research: sources/bpf-next/tools/perf/util/stat-display.c

Source group: `group-004561-abdf98b9554e`
Grouped report: `Docs/researches/groups/group-004561-abdf98b9554e_research.md`

## `sources/bpf-next/tools/perf/util/stat-display.c`
- Purpose: formatting/output engine for `perf stat`, covering standard text, CSV, and JSON, with support for aggregation modes, interval output, cgroups, metric-only mode, and iostat integration.
- Important symbols/config: width constants (`MGROUP_LEN`, `METRIC_LEN`, etc.), aggregation label tables (`aggr_header_lens/csv/std`), `struct outstate`, and a large set of `print_*` helpers culminating in `evlist__print_counters()`.
- Dependencies/integration: consumes `perf_stat_config`, `evlist/evsel`, aggregation maps, metric printers from `stat-shadow.c`, cgroup support, hybrid PMU detection, and iostat hooks. It is the final presentation layer after counters and metrics are computed.
- Risks/study notes: logic branches heavily on `csv_output`, `json_output`, `metric_only`, and aggregation mode, so format regressions are easy to introduce. Output alignment is manual and duplicated across modes. Several functions depend on side effects in `outstate` (`first`, `newline`, `csv_col_pad`), making call order significant.

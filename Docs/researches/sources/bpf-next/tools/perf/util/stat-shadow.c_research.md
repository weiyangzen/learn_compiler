# Research: sources/bpf-next/tools/perf/util/stat-shadow.c

Source group: `group-004561-abdf98b9554e`
Grouped report: `Docs/researches/groups/group-004561-abdf98b9554e_research.md`

## `sources/bpf-next/tools/perf/util/stat-shadow.c`
- Purpose: computes and prints derived perf metrics (“shadow stats”) from raw event counts using metric expressions and metricgroup metadata.
- Important symbols/config: `prepare_metric()` loads expression variables from event stats; `generic_metric()` evaluates `metric_expr` and `metric_threshold`; `perf_stat__print_shadow_stats_metricgroup()` iterates grouped metrics; `perf_stat__skip_metric_event()` suppresses non-driving events in default metricgroups.
- Dependencies/integration: depends on expression parsing (`expr`), metricgroup lookup, PMU metadata and scaling, evlist traversal, cgroups, iostat, and `perf_stat_output_ctx` callbacks from `stat-display.c`.
- Risks/study notes: event-to-metric binding has special cases for tool PMUs and uncore aliasing; wrong `aggr_idx` selection would silently skew derived metrics. Unsupported or non-running events become `NAN`, which is intentional to avoid misleading zeroes. Header printing caches `last_name`/`last_pmu` statically, so behavior is stateful across calls.

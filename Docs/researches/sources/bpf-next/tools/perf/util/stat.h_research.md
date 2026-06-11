# Research: sources/bpf-next/tools/perf/util/stat.h

Source group: `group-004561-abdf98b9554e`
Grouped report: `Docs/researches/groups/group-004561-abdf98b9554e_research.md`

## `sources/bpf-next/tools/perf/util/stat.h`
- Purpose: shared types and APIs for perf stat collection, aggregation, metric printing, and event formatting.
- Important symbols/config: `struct stats`, `struct perf_stat_aggr`, `struct perf_stat_evsel`, `enum aggr_mode`, `struct perf_stat_config`, `enum metric_threshold_classify`, and `struct perf_stat_output_ctx`.
- Dependencies/integration: ties together cpumap/counts types, event lists/selectors, target/session/event interfaces, and display callbacks.
- Risks/study notes: `perf_stat_config` is a large cross-cutting control structure; changes here affect collection, formatting, metric evaluation, iostat, and aggregation behavior simultaneously.

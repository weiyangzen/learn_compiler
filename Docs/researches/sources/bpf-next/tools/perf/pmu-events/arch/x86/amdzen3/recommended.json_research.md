# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen3/recommended.json

Source group: `group-004460-16e0965bb7ff`
Grouped report: `Docs/researches/groups/group-004460-16e0965bb7ff_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen3/recommended.json`
- Purpose: curated Zen 3 alias/metric layer intended for user-facing perf metrics rather than raw vendor event names.
- Important symbols/config: derived metrics include `branch_misprediction_ratio`, `all_l2_cache_*`, `l3_read_miss_latency`, `op_cache_fetch_miss_ratio`, `ic_fetch_miss_ratio`, `macro_ops_dispatched`, and DFPMC bandwidth aggregates with explicit `ScaleUnit` and one `MetricConstraint`.
- Dependencies/integration/risks: expressions reference symbols from `core.json`, `cache.json`, `memory.json`, `other.json`, and `data-fabric.json`; the main study point is unit discipline, because formulas embed divisors, MiB beat scales, and assumptions like `NO_GROUP_EVENTS`.

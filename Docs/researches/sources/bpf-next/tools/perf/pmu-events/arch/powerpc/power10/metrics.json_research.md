# Research: sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power10/metrics.json

Source group: `group-004452-9b061a9f9954`
Grouped report: `Docs/researches/groups/group-004452-9b061a9f9954_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power10/metrics.json`
- Purpose: derived `perf` metric catalog for POWER10 core PMU events; it converts raw `PM_*` counters into CPI, IPC, miss-rate, locality, translation, and stall-breakdown metrics.
- Important symbols/config: `MetricName`, `MetricExpr`, `MetricGroup`, optional `ScaleUnit`, and human-facing `BriefDescription`. `MetricGroup` is semicolon-delimited in places, so one metric can appear in multiple views.
- Dependencies: most expressions depend on raw POWER10 events defined in sibling event JSONs (`pmc.json`, `pipeline.json`, `others.json`, `translation.json`) and some data-source events whose names match older POWER8-style catalogs. A few expressions depend on earlier derived metrics, e.g. `DCACHE_MISS_CPI` uses `DMISS_L3MISS_STALL_CPI` and `RUN_CPI`.
- Integration role: this is the highest-level user-facing layer for `perf stat` style reporting; renaming `MetricName` or changing formulas changes the exposed tooling interface.
- Risks: there is at least one duplicate metric name (`DISPATCH_STALL_FETCH_CPI` appears twice), one typo in a public metric (`EXEC_STALL_UNKOWN_CPI`), and many divisions have no explicit zero guard. Some descriptions say “percentage” while the expression is a raw ratio or lacks `* 100`, so unit consistency depends on external parser behavior.
- Study notes: the file is organized around pipeline phases (`DISPATCH_*`, `ISSUE_*`, `EXEC_*`, `COMPLETION_*`), then cache/memory reload provenance (`PM_DATA_FROM_*`, `PM_INST_FROM_*`), then translation/page-size metrics. `PM_RUN_INST_CMPL` is the dominant denominator for run-latch-qualified behavior.

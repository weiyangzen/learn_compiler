# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/icelake/icl-metrics.json

Source group: `group-004493-66af7ff00741`
Grouped report: `Docs/researches/groups/group-004493-66af7ff00741_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/icelake/icl-metrics.json`
- Purpose: large derived-metric catalog for Ice Lake, combining raw PMU events into power, SoC, TSX, IPC/CPI, and full Top-Down Microarchitecture Analysis (TMA) hierarchies from L1 through L6.
- Important symbols/configuration: `MetricExpr` is the core DSL; `MetricGroup`, `MetricgroupNoGroup`, and `DefaultMetricgroupName` control UI grouping; `MetricConstraint: NO_GROUP_EVENTS` marks formulas that should not be auto-grouped; `MetricThreshold` encodes heuristic alerts.
- Dependencies: formulas reference raw event names from `frontend.json`, `pipeline.json`, `memory.json`, `other.json`, and uncore files, plus pseudo-events/functions such as `msr@tsc@`, `power@energy-pkg@`, `cstate_*`, `duration_time`, `#SMT_on`, `#num_dies`, `#num_cpus_online`, and `has_event(...)`. Group labels depend on `metricgroups.json`.
- Integration role: this is the semantic layer that turns PMU counts into actionable analysis. It defines top-level TMA categories (`tma_frontend_bound`, `tma_backend_bound`, `tma_bad_speculation`, `tma_retiring`), detailed bottleneck decompositions, and “info” helper metrics for code mix, bandwidth, latency, and branch behavior.
- Risks: the dependency graph is deep and heavily transitive; a missing raw event or group name breaks many downstream metrics. Many formulas are explicitly approximate, mix per-thread/per-core/per-package domains, or rely on guards like `max`, `min`, and `if` to avoid divide-by-zero, so silent interpretation errors are possible even when syntax is valid.
- Study notes: useful reading order is top-down. Start with `tma_*_bound` L1/L2 metrics, then fetch/memory/core subtrees, then bottleneck-estimate composites, then the `tma_info_*` helper metrics that expose the raw behavioral evidence behind the percentages.

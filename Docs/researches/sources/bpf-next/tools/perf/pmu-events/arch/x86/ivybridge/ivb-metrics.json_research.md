# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/ivybridge/ivb-metrics.json

Source group: `group-004497-e324b01994a1`
Grouped report: `Docs/researches/groups/group-004497-e324b01994a1_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/ivybridge/ivb-metrics.json`
- Purpose: derived metric catalog for Ivy Bridge, combining raw PMU events into topdown, memory, FP, power, SMT, and summary metrics.
- Important symbols/config: each metric uses `MetricName`, `MetricExpr`, `MetricGroup`, and often `MetricThreshold`, `MetricConstraint`, or `ScaleUnit`. The file spans both simple ratios like residency/utilization and complex heuristic estimates such as `tma_memory_bound`, `tma_mem_latency`, and `tma_contested_accesses`.
- Dependencies: this is the most cross-linked file in the subset. It depends on raw events from cache/frontend/floating-point/memory files, on group labels from `metricgroups.json`, and on non-PMU sources like `msr@...`, `power@energy-pkg@`, `duration_time`, and `#SMT_on`/`#num_cpus_online` style runtime variables.
- Integration role: converts raw PMU events into user-facing perf metrics and topdown hierarchy nodes. It is effectively the semantic layer of the Ivy Bridge PMU description.
- Risks: some formulas reference events not visible in this subset under the exact same names, notably `DTLB_*_WALK_DURATION` and `ITLB_MISSES.WALK_DURATION`, while the visible virtual-memory file for Ice Lake used `WALK_PENDING`/`WALK_ACTIVE`; for Ivy Bridge, the backing definitions are not shown here. Many formulas are heuristic approximations with model-specific constants, so they should not be read as exact latencies.
- Study notes: read topdown roots first: `tma_frontend_bound`, `tma_bad_speculation`, `tma_backend_bound`, `tma_retiring`; then descend into L2/L3/L4 categories. The metric groups embedded in `MetricGroup` strings are as important as the formulas because they determine how perf presents the hierarchy.

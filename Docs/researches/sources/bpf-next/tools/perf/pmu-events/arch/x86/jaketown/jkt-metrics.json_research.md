# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/jaketown/jkt-metrics.json

Source group: `group-004502-a842c485e8e1`
Grouped report: `Docs/researches/groups/group-004502-a842c485e8e1_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/jaketown/jkt-metrics.json`
- Purpose: defines derived Jaketown metrics as expressions over raw PMU events and MSRs, spanning power residency, uncore frequency, SMI visibility, and a full topdown-style performance taxonomy.
- Important symbols/configuration: each metric has `MetricName`, `MetricExpr`, groups, and often `MetricThreshold`. Expressions reference raw events from multiple files, e.g. `UNC_M_CAS_COUNT.*`, `FP_COMP_OPS_EXE.*`, `SIMD_FP_256.*`, `IDQ_*`, `DTLB_*`, and `BACLEARS.ANY`. Some metrics declare `MetricConstraint` such as `NO_GROUP_EVENTS` or `NO_GROUP_EVENTS_SMT`.
- Dependencies/integration: this file sits above the event catalog and depends on the event names being stable across the raw JSON files. It also depends on perf’s metric-expression engine supporting conditional expressions, aliases like `#SMT_on`, and synthetic sources such as `msr@tsc@`, `duration_time`, and `#num_dies`.
- Integration role: converts low-level events into user-facing ratios and diagnoses: topdown L1-L5 nodes, memory-bandwidth/latency heuristics, FP mix, residency percentages, and system-level bandwidth/frequency summaries.
- Risks: the formulas are approximate heuristics, not architectural truths. Several metrics explicitly warn about overcounting, SMT sensitivity, or overlapping categories. Because expressions name raw events textually, renaming an event in the source catalogs would break metric resolution.
- Risks: there is cross-unit coupling inside expressions, e.g. core events mixed with uncore `UNC_M_*` or cbox clocks. Grouping constraints and multiplexing accuracy therefore matter more here than for raw event use.
- Study notes: read this file in two passes. First, treat it as a dependency graph from raw event names to user metrics. Second, identify the metric families: residency/power, topdown L1-L5, memory hierarchy, frontend pathologies, and FP/HPC summaries.

# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/ivytown/ivt-metrics.json

Source group: `group-004498-5d7a2848e70c`
Grouped report: `Docs/researches/groups/group-004498-5d7a2848e70c_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/ivytown/ivt-metrics.json`
- Purpose: large derived-metric library for Ivytown, implementing topdown breakdown, memory hierarchy diagnosis, FP mix, power/SMT/system summaries, and socket/uncore summaries.
- Important symbols/configuration: each metric uses `MetricName`, `MetricExpr`, `MetricGroup`, and often `MetricThreshold`, `ScaleUnit`, or `MetricConstraint`; formulas reference both raw event names and synthetic helper metrics such as `tma_info_thread_clks`, `tma_info_thread_slots`, and `tma_info_system_time`.
- Dependencies: this file depends transitively on nearly every core/uncore event file in the prompt, plus external metric namespaces like `msr@...@`, `cstate_*`, `power@...@`, and some uncore events not shown here such as `UNC_M_CAS_COUNT.*` and `UNC_C_TOR_*`.
- Integration role: it is the semantic layer that turns raw PMU names into actionable performance diagnoses, especially Intel topdown categories (`tma_frontend_bound`, `tma_backend_bound`, `tma_bad_speculation`, `tma_retiring`) and their descendants.
- Risks: formula integrity is fragile because names, units, and count domains must align; several expressions rely on `NO_GROUP_EVENTS` or SMT-sensitive branches, so grouping or multiplexing errors can distort results badly.
- Risks: some formulas reference events not present in the visible subset, so this file is not self-contained; successful evaluation depends on the wider PMU event database and perf metric parser behavior.
- Study notes: start with helper metrics (`tma_info_*`), then level-1 topdown metrics, then descend into L2/L3/L4/L5/L6 groups; the group tags are the navigation index for this file.

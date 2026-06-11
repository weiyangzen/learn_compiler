# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/haswell/hsw-metrics.json

Source group: `group-004489-9d1fc6c87bd1`
Grouped report: `Docs/researches/groups/group-004489-9d1fc6c87bd1_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/haswell/hsw-metrics.json`
Defines derived Haswell `perf` metrics rather than raw PMU events. The file is the top-down analysis layer: power/C-state residency, SMT/utilization summaries, frontend/backend breakdowns, cache/memory bottlenecks, port pressure, and many advisory thresholded metrics.

Important symbols are `MetricName`, `MetricExpr`, `MetricGroup`, optional `MetricThreshold`, `MetricConstraint`, and `ScaleUnit`. `MetricExpr` depends heavily on raw event names from the Haswell event JSONs in this prompt (`BR_*`, `IDQ_*`, `UOPS_*`, `MEM_*`, `DTLB_*`, `OFFCORE_*`, `UNC_*`) plus perf pseudo-events like `msr@tsc@`, `power@energy-pkg@`, `duration_time`, `cstate_*`, and topology variables like `#SMT_on`, `#core_wide`, `#num_dies`, `#num_cpus_online`.

Integration role is central: `perf stat`/metric evaluation uses these expressions and group tags to present high-level performance diagnoses. The `MetricGroup` strings tie directly into [metricgroups.json](/home/sansha/Github/learn_compiler/sources/bpf-next/tools/perf/pmu-events/arch/x86/haswell/metricgroups.json), and many metrics recursively depend on other metrics in this same file (`tma_backend_bound`, `tma_memory_bound`, `tma_fetch_latency`, etc.).

Main risks are expression fragility and architecture specificity. Many formulas assume Haswell port layout, fixed pipeline width, SMT semantics, offcore encodings, or uncore availability; `NO_GROUP_EVENTS` and `NO_GROUP_EVENTS_SMT` indicate scheduling constraints that can break collection if ignored. Study notes: start with the Level 1 metrics (`tma_frontend_bound`, `tma_bad_speculation`, `tma_backend_bound`, `tma_retiring`), then follow the `TopdownL2`/`L3` descendants to see how the file decomposes stall sources.

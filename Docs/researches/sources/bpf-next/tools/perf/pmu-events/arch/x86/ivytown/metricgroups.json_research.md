# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/ivytown/metricgroups.json

Source group: `group-004498-5d7a2848e70c`
Grouped report: `Docs/researches/groups/group-004498-5d7a2848e70c_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/ivytown/metricgroups.json`
- Purpose: defines human-readable descriptions for metric groups referenced by `MetricGroup` fields in the metrics file.
- Important symbols/configuration: keys cover topdown levels (`TopdownL1`..`TopdownL6`, `tma_L1_group`..`tma_L6_group`), topical buckets (`MemoryBW`, `Frontend`, `Flops`, `SoC`, `SMT`), and issue-oriented tags (`tma_issue*`).
- Dependencies: `ivt-metrics.json` relies on these identifiers for grouping, browsing, and documentation; the file itself contains no formulas or PMU programming.
- Integration role: this is metadata that makes the metrics navigable in tooling and keeps the large metric set organized by hierarchy and theme.
- Risks: naming variants coexist (`MachineClears` and `Machine_Clears`, `MemoryBW` and `Memory_BW`), so consumers must not assume normalized group names.
- Study notes: use this file as the legend for interpreting `MetricGroup` strings in the metrics catalog.

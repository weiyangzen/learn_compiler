# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/haswell/metricgroups.json

Source group: `group-004489-9d1fc6c87bd1`
Grouped report: `Docs/researches/groups/group-004489-9d1fc6c87bd1_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/haswell/metricgroups.json`
This is a taxonomy file. It maps short group identifiers used in metric definitions to human-readable descriptions, mostly for Top-down Microarchitecture Analysis and related issue categories.

Important symbols are the group keys themselves: broad user-facing groups like `Backend`, `Frontend`, `MemoryBW`, `Power`, and the structured top-down groups `TopdownL1` through `TopdownL6`, `tma_L1_group` through `tma_L6_group`, plus contributor/issue group tags such as `tma_backend_bound_group` and `tma_issueFB`.

Its primary dependency is [hsw-metrics.json](/home/sansha/Github/learn_compiler/sources/bpf-next/tools/perf/pmu-events/arch/x86/haswell/hsw-metrics.json), whose `MetricGroup` fields reference these strings. Integration-wise, this file is metadata that lets `perf` label and organize metrics consistently without hardcoding descriptions elsewhere.

Risks are low but semantic drift is possible: duplicated or near-duplicate keys (`MachineClears` vs `Machine_Clears`, `MemoryBW` vs `Memory_BW`, `MemoryLat` vs `Memory_Lat`) can confuse consumers if group normalization is inconsistent. Study notes: this file is best read as the legend for the `MetricGroup` vocabulary used across Haswell metrics.

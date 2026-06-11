# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/skylake/metricgroups.json

Source group: `group-004524-aa90c33155b9`
Grouped report: `Docs/researches/groups/group-004524-aa90c33155b9_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/skylake/metricgroups.json`
- Purpose: string map of metric-group names to human-readable descriptions, mostly for top-down microarchitecture analysis organization.
- Important symbols/configuration: keys include broad categories (`Backend`, `Frontend`, `Mem`, `Compute`), issue-oriented tags (`tma_issue*`), and hierarchy levels (`TopdownL1`..`TopdownL6`, `tma_L1_group`..`tma_L6_group`). Values are short provenance/meaning strings rather than formulas.
- Dependencies: this file does not define metrics directly; it depends on metric definitions elsewhere using these group labels consistently.
- Integration role: acts as taxonomy metadata. It gives the grouping vocabulary that can be attached to event-derived metrics for UI, reporting, or filtering.
- Risks: several names are near-duplicates or legacy aliases (`MachineClears` vs `Machine_Clears`, `MemoryBW` vs `Memory_BW`, `TopdownL*` vs `tma_L*_group`). Consumers need normalization rules if they want stable grouping.
- Study notes: this file is best read as a controlled vocabulary, not executable configuration. The dense `tma_*` namespace shows strong alignment with top-down analysis layers and issue drilldowns.

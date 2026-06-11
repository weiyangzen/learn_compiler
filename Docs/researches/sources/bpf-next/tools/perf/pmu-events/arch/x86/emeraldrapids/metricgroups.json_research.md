# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/emeraldrapids/metricgroups.json

Source group: `group-004480-196f2ee71e47`
Grouped report: `Docs/researches/groups/group-004480-196f2ee71e47_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/emeraldrapids/metricgroups.json`
- Purpose: declarative name-to-description map for Emerald Rapids metric groups. It does not define formulas or events; it labels group identifiers that other perf PMU metric data can attach to for UI/help text and top-down hierarchy presentation.
- Important symbols/configuration: most keys are high-level group tags such as `Backend`, `Frontend`, `MemoryBound`, `Pipeline`, `PortsUtil`, and many `tma_*` groups. The `TopdownL1`...`TopdownL6` and `tma_L1_group`...`tma_L6_group` entries explicitly mark top-down breakdown levels. Issue-specific tags like `tma_issueFB`, `tma_issueTLB`, `tma_issueSyncxn` suggest secondary clustering for diagnostic drill-down.
- Dependencies: depends on other PMU metric/event definitions using these exact group names. The repeated text `"Grouping from Top-down Microarchitecture Analysis Metrics spreadsheet"` indicates this file is a metadata companion to externally maintained Intel TMA taxonomy rather than a standalone source of truth.
- Integration role: likely consumed by perf’s pmu-events generation/parsing pipeline so metric groups show stable names and descriptions for `perf list`, metric browsing, or report grouping on Emerald Rapids.
- Risks: there are parallel naming schemes (`MachineClears` and `Machine_Clears`, `MemoryBW` and `Memory_BW`, `TopdownL*` and `tma_L*_group`) that can drift semantically or create duplicate-category handling issues if downstream code assumes canonical names. Because descriptions are very generic, incorrect or stale group membership would not be detectable from this file alone.
- Study notes: treat this as taxonomy metadata, not executable logic. The most useful reading strategy is to map these keys against actual metric formulas elsewhere, especially the `tma_*` families and level tags, to understand how Emerald Rapids top-down analysis is assembled.

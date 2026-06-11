# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/tigerlake/metricgroups.json

Source group: `group-004531-94cfb787ba54`
Grouped report: `Docs/researches/groups/group-004531-94cfb787ba54_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/tigerlake/metricgroups.json`
- Purpose: Metadata dictionary of Tiger Lake metric-group names to short descriptions, mostly for Top-down Microarchitecture Analysis and related thematic bundles.
- Important symbols/config: Contains high-level labels (`Frontend`, `Backend`, `MemoryBound`, `Flops`, `Power`, `TopdownL1`-`TopdownL6`) and many lower-level `tma_*_group` names that classify contributing metrics rather than define formulas.
- Dependencies/integration: Depends on metric definitions existing elsewhere; this file is grouping metadata only. It ties the event corpus into perf’s presentation layer by naming rollups and issue-focused bundles.
- Risks/study notes: No formulas or event references are present here, so it cannot stand alone for metric derivation. There is visible duplication/near-duplication (`MachineClears` vs `Machine_Clears`, `Mem` vs `Memory_*`, `TopdownL*` and `tma_L*_group`), which downstream UI must normalize carefully.

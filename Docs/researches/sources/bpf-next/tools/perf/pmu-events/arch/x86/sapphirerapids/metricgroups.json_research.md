# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/sapphirerapids/metricgroups.json

Source group: `group-004517-2f77bd2e931c`
Grouped report: `Docs/researches/groups/group-004517-2f77bd2e931c_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/sapphirerapids/metricgroups.json`
- Purpose: string-to-description map for metric group names, especially top-down microarchitecture analysis groupings.
- Important symbols/config: broad categories (`Frontend`, `Backend`, `Mem`, `Flops`, `CacheMisses`, etc.), level labels (`TopdownL1`..`TopdownL6`, `tma_L1_group`..`tma_L6_group`), and many specialized `tma_*_group` keys for issue-specific or category-specific rollups.
- Dependencies/integration: this file is naming metadata rather than event definitions; it likely groups formulas or metrics defined elsewhere, but only the group taxonomy is visible here.
- Risks: many near-duplicate labels exist (`MachineClears` vs `Machine_Clears`, `MemoryBW` vs `Memory_BW`, `TopdownL*` vs `tma_L*_group`), so downstream tooling must normalize carefully.
- Study notes: use this as the vocabulary index for perf metric presentation; it tells you which analysis lenses the Sapphire Rapids event set is intended to support even though formulas are not shown here.

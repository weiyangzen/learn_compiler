# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/icelakex/metricgroups.json

Source group: `group-004495-fc96dd4e961f`
Grouped report: `Docs/researches/groups/group-004495-fc96dd4e961f_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/icelakex/metricgroups.json`
- Purpose: label-to-description map for metric groups used by the `icx-metrics.json` catalog.
- Important symbols/configuration:
  - Keys are group names such as `TopdownL1`..`TopdownL6`, `Backend`, `Frontend`, `MemoryBW`, `Offcore`, `SMT`, and many `tma_*_group` contributor buckets.
  - Most non-topdown groups share the generic description “Grouping from Top-down Microarchitecture Analysis Metrics spreadsheet”.
  - Some groups encode hierarchy (`TopdownL*`, `tma_L*_group`); others encode issue/bottleneck clusters (`tma_issueBW`, `tma_issueTLB`, `tma_issueSyncxn`).
- Dependencies:
  - Consumed by metrics via their `MetricGroup` strings.
  - Depends on exact string agreement with `icx-metrics.json`; there is no visible aliasing beyond literal names.
- Integration role: provides human-readable grouping metadata so `perf` can organize and explain metric families consistently.
- Risks:
  - Naming duplication and near-duplicates (`MachineClears` vs `Machine_Clears`, `MemoryBW` vs `Memory_BW`, `MemoryLat` vs `Memory_Lat`) increase the chance of fragmented grouping.
  - Because most descriptions are generic, semantic clarity depends more on naming discipline than on this file’s text.
- Study notes:
  - Use this as an index, not as normative logic.
  - The most important entries are the Topdown levels and the contributor groups that mirror `tma_*` formulas.

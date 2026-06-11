# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/lunarlake/metricgroups.json

Source group: `group-004508-ee2e4bdab43b`
Grouped report: `Docs/researches/groups/group-004508-ee2e4bdab43b_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/lunarlake/metricgroups.json`
- Purpose: string map from metric-group key to short description; this is metadata, not event encoding.
- Important symbols: broad spreadsheet-derived groups (`Backend`, `Frontend`, `MemoryBound`, `Pipeline`, `Summary`), explicit topdown levels (`TopdownL1`..`TopdownL6`, `tma_L1_group`..`tma_L6_group`), and many `tma_*_group` contributor buckets plus `tma_issue*` issue tags.
- Dependencies/integration: useful only if other Lunarlake metric definitions reference these exact keys; path placement under `tools/perf/pmu-events` suggests perf uses it to label/group derived metrics.
- Risks: many near-duplicates and aliases (`MachineClears` vs `Machine_Clears`, `MemoryBW` vs `Memory_BW`, `load_store_bound` vs `Load_Store_Miss`) make drift and typo breakage likely; most descriptions are generic provenance text rather than semantic definitions.
- Study notes: treat this as the vocabulary layer for TMA grouping; the explicit level-group entries are the highest-signal part.

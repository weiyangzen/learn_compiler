# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/rocketlake/metricgroups.json

Source group: `group-004514-1ae6fd86c4f9`
Grouped report: `Docs/researches/groups/group-004514-1ae6fd86c4f9_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/rocketlake/metricgroups.json`
- Purpose: name-to-description map for Rocket Lake metric groups, especially Top-down Microarchitecture Analysis groupings and issue-oriented buckets.
- Important symbols/configuration: keys are group identifiers (`TopdownL1`, `tma_backend_bound_group`, `MemoryLat`, `Flops`, `DSB`, `tma_issueTLB`, etc.); values are short labels describing grouping intent, not formulas or event lists.
- Structure: it mixes user-facing thematic groups (`CacheHits`, `Compute`, `MemoryBound`) with detailed internal/topdown group namespaces (`tma_L1_group` through `tma_L6_group`, `tma_*_group`, `tma_issue*`).
- Integration role: metadata layer for organizing metrics into families; unlike event JSON files, this does not define encodings, only taxonomy.
- Risks: many near-duplicate names differ only by casing or naming convention (`MachineClears` vs `Machine_Clears`, `TopdownL*` vs `tma_L*_group`, `MemoryBW` vs `Memory_BW`), which can create lookup ambiguity if normalization is aggressive.
- Study notes: this file is best read as a controlled vocabulary. It tells you what grouping labels exist, but not how metrics are computed or which events populate them.

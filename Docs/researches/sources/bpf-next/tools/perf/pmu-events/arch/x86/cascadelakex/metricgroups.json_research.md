# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/cascadelakex/metricgroups.json

Source group: `group-004475-c8583343de85`
Grouped report: `Docs/researches/groups/group-004475-c8583343de85_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/cascadelakex/metricgroups.json`
Purpose: static group-name catalog for CascadelakeX perf metrics. It maps human-facing metric group identifiers to short descriptions, mostly for Top-down Microarchitecture Analysis (TMA) taxonomy and spreadsheet-derived group labels.

Important symbols/configuration: keys are the only real payload. There are broad groups like `Backend`, `Frontend`, `Mem`, `Pipeline`, `Summary`; topdown hierarchy groups like `TopdownL1`..`TopdownL6` and duplicate lowercase-style aliases `tma_L1_group`..`tma_L6_group`; many category-specific `tma_*_group` entries such as `tma_backend_bound_group`, `tma_memory_bound_group`, `tma_ports_utilization_group`; and issue buckets like `tma_issue2P`, `tma_issueTLB`, `tma_issueSyncxn`. Several near-duplicates are intentional compatibility points, e.g. `MachineClears` and `Machine_Clears`, `MemoryBW` and `Memory_BW`, `MemoryLat` and `Memory_Lat`.

Dependencies/integration role: this file is data-only and depends on perf-side parsers understanding JSON object mappings from group name to description. It complements metric definition files by giving named group metadata for UI/report grouping, especially TMA drilldown levels and category rollups.

Risks: semantics live entirely in string keys, so typos or inconsistent naming will silently break lookups. Duplicated synonymous groups suggest backward-compatibility burden and possible fragmentation if producers/consumers choose different spellings. Descriptions are generic and do not encode validation rules, so correctness depends on external metric files matching these exact names.

Study notes: treat this as a controlled vocabulary, not executable logic. The most important thing to learn is the naming convention split between legacy broad groups, explicit `TopdownL*`, and `tma_*` category groups, since downstream metrics likely attach to one or more of these keys.

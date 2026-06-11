# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/jaketown/counter.json

Source group: `group-004502-a842c485e8e1`
Grouped report: `Docs/researches/groups/group-004502-a842c485e8e1_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/jaketown/counter.json`
- Purpose: small topology/config table declaring how many fixed and generic counters exist per PMU `Unit` on Jaketown.
- Important symbols/configuration: each object maps `Unit` to `CountersNumFixed` and `CountersNumGeneric`. Examples: `core` has `3` fixed and `4` generic; `UBOX` and `IRP` expose only `2` generic; `R3QPI` exposes `3`.
- Dependencies/integration: this file is consumed by perf’s PMU-events infrastructure to validate grouping/schedulability against hardware counter availability for each unit.
- Integration role: acts as capacity metadata for all the per-unit event JSON files. Without this table, event definitions alone would not tell perf how many simultaneous counters a PMU supports.
- Risks: mismatches between this file and per-event `Counter` constraints would cause confusing scheduling or multiplexing behavior. It is metadata, but practically ABI-relevant because user-visible group feasibility depends on it.
- Study notes: this file is the shortest path to understanding why some uncore groups fail: not all units have four counters, and fixed counters are only declared for `core`.

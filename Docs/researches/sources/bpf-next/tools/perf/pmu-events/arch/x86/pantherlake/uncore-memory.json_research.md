# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/pantherlake/uncore-memory.json

Source group: `group-004514-1ae6fd86c4f9`
Grouped report: `Docs/researches/groups/group-004514-1ae6fd86c4f9_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/pantherlake/uncore-memory.json`
- Purpose: tiny uncore iMC catalog for DRAM traffic accounting on Panther Lake.
- Important fields: `EventName`, `EventCode`, `Counter`, `PerPkg`, `Unit`. All entries use `Unit: "iMC"` and `PerPkg: "1"`, marking package-scoped integrated-memory-controller counters rather than per-core PMU events.
- Notable events: `UNC_M_CAS_COUNT_RD`, `UNC_M_CAS_COUNT_WR`, and `UNC_M_TOTAL_DATA`; the last counts 32-byte chunks per DDR channel and is the only bandwidth-like aggregate in the file.
- Dependencies/configuration: only counters `0..4` are exposed here; no `UMask` or MSR override is shown, so the schema is simpler than core PMU tables.
- Integration role: provides the uncore-memory subset of Panther Lake PMU metadata, complementing core/atom pipeline files with package-level DRAM activity.
- Risks: the file is intentionally minimal, so analysis built only from it will miss LLC/offcore context; `UNC_M_TOTAL_DATA` counts chunks, not bytes directly, so consumers must scale correctly.
- Study notes: good starting point for package bandwidth metrics; pair reads/writes with `TOTAL_DATA` when checking whether tooling distinguishes commands from transferred data.

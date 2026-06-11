# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/grandridge/uncore-power.json

Source group: `group-004485-f9b06812c13c`
Grouped report: `Docs/researches/groups/group-004485-f9b06812c13c_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/grandridge/uncore-power.json`
- Purpose: Minimal Grand Ridge power-control PMU table, currently exposing only `UNC_P_CLOCKTICKS` for the `PCU`.
- Important symbols/config: `Unit: "PCU"`, `EventCode: "0x01"`, `PerPkg: "1"`, counters `0..3`. `PublicDescription` clarifies this is a fixed-rate 1 GHz wall-time-style clock source.
- Dependencies/integration: Serves as the PCU entry in the same perf uncore event hierarchy as the larger cache/IIO/IMC tables.
- Risks/study notes: The file is tiny, so completeness is the main open question. The clocktick event is useful as a denominator/reference but offers no direct power-state breakdown by itself.

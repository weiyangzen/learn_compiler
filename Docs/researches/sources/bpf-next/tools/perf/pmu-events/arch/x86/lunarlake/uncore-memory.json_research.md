# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/lunarlake/uncore-memory.json

Source group: `group-004508-ee2e4bdab43b`
Grouped report: `Docs/researches/groups/group-004508-ee2e4bdab43b_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/lunarlake/uncore-memory.json`
- Purpose: Lunarlake integrated-memory-controller (`iMC`) uncore memory traffic and thermal counters.
- Important symbols/config: `UNC_M_CAS_COUNT_RD`, `UNC_M_CAS_COUNT_WR`, `UNC_M_TOTAL_DATA`, plus experimental thermal state indicators `UNC_M_DRAM_THERMAL_HOT/WARM`; all are `PerPkg: "1"` on counters `0..4`.
- Dependencies/integration: package-level uncore PMU data for DRAM bandwidth/accounting; `UNC_M_TOTAL_DATA` explicitly counts 32-byte chunks per DDR channel.
- Risks: counts are not directly bytes or requests without scaling; thermal events are flagged `Experimental`, so stability/portability is lower.
- Study notes: `CAS_COUNT_*` is command-oriented, `TOTAL_DATA` is transfer-oriented; do not mix them without a clear derived-metric formula.

# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/lunarlake/pipeline.json

Source group: `group-004508-ee2e4bdab43b`
Grouped report: `Docs/researches/groups/group-004508-ee2e4bdab43b_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/lunarlake/pipeline.json`
- Purpose: the main Lunarlake pipeline/front-end/back-end/branch/topdown event inventory.
- Important symbols/config: large families include `ARITH.*`, `BR_INST_RETIRED.*`, `BR_MISP_RETIRED.*`, `CPU_CLK_UNHALTED.*`, `EXE_ACTIVITY.*`, `INT_MISC.*`, `LSD.*`, `MACHINE_CLEARS.*`, `MEMORY_STALLS.*`, `TOPDOWN.*`, `UOPS_*`, and `INST_RETIRED.*`; fixed counters and programmable counters are both used, and some precise-cost events are exposed as `*_COST`.
- Dependencies/integration: several events depend on architectural fixed counters, PEBS/precise-retire-latency behavior, MSR side configuration (`MSRIndex 0x3F7` in some cases), or PMU-specific unit selection (`cpu_atom` vs `cpu_core`).
- Risks: this file mixes aliases, deprecated events, unit-specific duplicates, and counter-restricted events (`Counter: "0"` or `"3"` in places); using the wrong unit or assuming identical semantics across atom/core will produce incorrect analysis.
- Study notes: this is the backbone for Lunarlake TMA and branch analysis. Read it by family, not linearly, and pay attention to whether a counter reports cycles, slots, occurrences, or retired instructions/uops.

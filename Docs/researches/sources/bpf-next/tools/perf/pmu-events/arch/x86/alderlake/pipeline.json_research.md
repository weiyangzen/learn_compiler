# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/alderlake/pipeline.json

Source group: `group-004458-c0c3f9c18b97`
Grouped report: `Docs/researches/groups/group-004458-c0c3f9c18b97_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/alderlake/pipeline.json`
- Purpose: broad execution-pipeline catalog for Alder Lake, spanning divider activity, branches, clocks, cycle activity, execution-port utilization, retirement, machine clears, top-down slots, and dispatch/issue/retire uop accounting.
- Important symbols/configuration: major families are `ARITH.*`, `BR_INST_RETIRED.*`, `BR_MISP_RETIRED.*`, `CPU_CLK_UNHALTED.*`, `CYCLE_ACTIVITY.*`, `EXE_ACTIVITY.*`, `INST_RETIRED.*`, `INT_MISC.*`, `INT_VEC_RETIRED.*`, `LSD.*`, `MACHINE_CLEARS.*`, `RESOURCE_STALLS.*`, `TOPDOWN.*`, `TOPDOWN_*`, `UOPS_*`. Fixed counters appear explicitly for `INST_RETIRED.ANY`, `CPU_CLK_UNHALTED.THREAD/REF_TSC`, and `TOPDOWN.SLOTS`.
- Dependencies: hybrid support is pervasive: atom and core often share names but not encodings. Top-down events depend on using the right denominator (`TOPDOWN.SLOTS`/`SLOTS_P`) and the right fixed/programmed counter choice. Some precise or filtered events use `MSRIndex: 0x3F7`.
- Integration role: this is the backbone PMU file for generic profiling and top-down analysis. It provides the canonical architectural and model-specific events most higher-level metrics will reference.
- Risks: this file contains many aliases and deprecations, including renamed divider events, renamed `RS_EMPTY.*`, and overlapping branch nomenclature. Multiple semantic layers coexist: clocks, instructions, uops, slots, and stalls should not be mixed casually. Atom-side `TOPDOWN_*` events are slot-oriented issue counters, while core-side `TOPDOWN.*` uses slot counters aligned to the architectural TMA model.
- Study notes: treat it as several subfiles in one: branch behavior, clock/timing base events, memory/execution stall activity, frontend-loop machinery (`LSD`), machine-clear/recovery signals, top-down slot accounting, and uop flow (`issued`/`executed`/`retired`/`dispatched`). For analysis work, establish denominators first: `CPU_CLK_UNHALTED.*`, `INST_RETIRED.*`, `TOPDOWN.SLOTS`.

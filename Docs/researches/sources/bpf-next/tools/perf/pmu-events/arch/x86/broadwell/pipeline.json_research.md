# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwell/pipeline.json

Source group: `group-004466-cb64872b90ae`
Grouped report: `Docs/researches/groups/group-004466-cb64872b90ae_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwell/pipeline.json`
- Purpose: main Broadwell core execution/pipeline event catalog covering branch execution/retirement/misprediction, cycle activity, instruction/uop flow, resource stalls, recovery, port usage, machine clears, LSD usage, and related backend/front-end indicators.
- Important symbols/configuration: major families include `BR_INST_EXEC.*`, `BR_INST_RETIRED.*`, `BR_MISP_EXEC.*`, `BR_MISP_RETIRED.*`, `CPU_CLK_*`, `CYCLE_ACTIVITY.*`, `INST_RETIRED.*`, `INT_MISC.*`, `LD_BLOCKS*`, `LSD.*`, `MACHINE_CLEARS.*`, `RESOURCE_STALLS.*`, `RS_EVENTS.*`, `UOPS_DISPATCHED_PORT.*`, `UOPS_EXECUTED.*`, `UOPS_EXECUTED_PORT.*`, `UOPS_ISSUED.*`, and `UOPS_RETIRED.*`. Fixed counters are used for architectural anchors like `INST_RETIRED.ANY`, `CPU_CLK_UNHALTED.THREAD`, and `CPU_CLK_UNHALTED.REF_TSC`.
- Dependencies: relies on Broadwell PMU support for PEBS, fixed counters, `AnyThread`, `EdgeDetect`, `Invert`, and `CounterMask`. Several events carry errata markers such as `BDW98`, `BDM61`, `BDM11`, and `BDM55`.
- Integration role: this is the core data source for perf analyses of control flow, throughput, stalls, and top-down style reasoning. Many higher-level metrics likely build from these architectural and microarchitectural primitives.
- Risks: several names are near-synonyms or aliases with slightly different scope, for example `CPU_CLK_THREAD_UNHALTED.*` versus `CPU_CLK_UNHALTED.*`, and `CYCLE_ACTIVITY.*_MISS` versus `*_PENDING`. Counter-mask and invert semantics are essential; misreading them changes an event from “count uops” to “count cycles satisfying a threshold.”
- Study notes: read this file by family, not linearly. The most reusable anchors are fixed-cycle/instruction events, branch retire/mispredict events, `RESOURCE_STALLS.*`, `CYCLE_ACTIVITY.*`, and the uop-dispatch/execute/retire families for locating whether pressure is at allocation, execution ports, or retirement.

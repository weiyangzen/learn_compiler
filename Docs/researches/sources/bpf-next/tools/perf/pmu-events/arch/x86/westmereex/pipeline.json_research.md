# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/westmereex/pipeline.json

Source group: `group-004534-c4f6c9caadac`
Grouped report: `Docs/researches/groups/group-004534-c4f6c9caadac_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/westmereex/pipeline.json`
- Purpose: the main execution-pipeline and control-flow event catalog for Westmere-EX, covering arithmetic units, branch prediction, fixed counters, decode/issue/execute/retire flow, machine clears, stalls, and port usage.
- Important symbols/config: branch families (`BR_INST_EXEC.*`, `BR_MISP_EXEC.*`, `BR_INST_RETIRED.*`, `BR_MISP_RETIRED.*`), clock families (`CPU_CLK_UNHALTED.*` including fixed counters), front-end pressure (`ILD_STALL.*`, `INST_DECODED.DEC0`, `LSD.*`, `UOPS_DECODED.*`), back-end pressure (`RESOURCE_STALLS.*`, `RAT_STALLS.*`, `MACHINE_CLEARS.*`), and throughput/port families (`UOPS_EXECUTED.*`, `UOPS_ISSUED.*`, `UOPS_RETIRED.*`). Several events use `AnyThread`, `CounterMask`, `Invert`, and `EdgeDetect` to express occupancy or stall-cycle semantics.
- Dependencies/integration role: this is the broadest performance-analysis source in the subset. It integrates fixed-counter naming with programmable equivalents and exposes PEBS-capable retired-event families for precise attribution.
- Risks: semantic subtlety is high. Many events are not simple counts but conditional encodings of cycles or transitions. There is at least one visible naming/description mismatch: `BR_MISP_EXEC.DIRECT_NEAR_CALL` is described as “Mispredicted non call branches executed,” which suggests either a copy/paste error or source-document inconsistency.
- Study notes: start by grouping events by pipeline stage rather than file order. The fixed/programmed duals (`INST_RETIRED.ANY` vs `ANY_P`, `CPU_CLK_UNHALTED.THREAD` vs `THREAD_P`) are especially useful for understanding how perf maps architectural concepts onto different counter types.

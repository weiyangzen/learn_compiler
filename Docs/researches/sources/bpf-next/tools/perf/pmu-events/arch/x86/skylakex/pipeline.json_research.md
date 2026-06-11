# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/skylakex/pipeline.json

Source group: `group-004526-2dcf61098a31`
Grouped report: `Docs/researches/groups/group-004526-2dcf61098a31_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/skylakex/pipeline.json`
Purpose: broad Skylake-X execution-pipeline PMU catalog spanning retired instructions/branches, speculation recovery, cycle activity, execution-port utilization, allocator/RS/uop flow, machine clears, LSD, and stall/resource events.

- Important symbols/configuration:
  - Branch families: `BR_INST_RETIRED.*`, `BR_MISP_EXEC.*`, `BR_MISP_RETIRED.*`; several carry errata `SKL091` and PEBS/non-PEBS variants.
  - Clock/instruction baselines: `CPU_CLK_UNHALTED.*`, `CPU_CLK_THREAD_UNHALTED.*`, `INST_RETIRED.*`; some use fixed counters (`Fixed counter 0/1/2`), others programmable counters.
  - Stall/activity families: `CYCLE_ACTIVITY.*`, `EXE_ACTIVITY.*`, `RESOURCE_STALLS.*`, `INT_MISC.*`, `RS_EVENTS.*`.
  - Uop flow families: `UOPS_ISSUED.*`, `UOPS_EXECUTED.*`, `UOPS_RETIRED.*`, plus port-specific dispatch with `UOPS_DISPATCHED_PORT.PORT_0`..`PORT_7`.
  - Front-end-adjacent execution data appears here too: `ILD_STALL.LCP`, `INST_DECODED.DECODERS`, `LSD.*`.
  - Common modifiers include `CounterMask`, `Invert`, `EdgeDetect`, `AnyThread`, `PEBS`, and errata tags `SKL091`, `SKL044`.
- Dependencies:
  - Depends on architectural fixed counters as well as model-specific programmable encodings.
  - Precise sampling variants rely on PEBS; some events constrain usable counters (`INST_RETIRED.PREC_DIST` on counter `1`, `INST_RETIRED.TOTAL_CYCLES_PS` on `0,2,3`).
- Integration role:
  - This is the core execution-side event table for `perf` on Skylake-X, supplying the raw counters needed for CPI, branch behavior, execution utilization, top-down back-end analysis, and issue/retire throughput studies.
  - It complements `frontend.json` and `memory.json` by covering the shared pipeline and retirement machinery.
- Risks:
  - Similar names hide important differences: `THREAD` vs `THREAD_P`, fixed vs programmable counters, precise vs non-precise retired-branch forms.
  - Errata markers matter operationally; events like retired branches/instructions may require caution in analysis.
  - Multiple “stall cycles” events use `Invert` plus `CounterMask`, so consumers must understand perf’s event qualification semantics, not just the event name.
- Study notes:
  - Read the file in layers: architectural baselines, branch/speculation events, memory-related cycle activity, then uop lifecycle from issue to execute to retire.
  - The port-dispatch block provides a direct map from PMU names to execution ports, useful for port-pressure studies.
  - `LSD.*`, `RS_EVENTS.EMPTY_*`, and `INT_MISC.RECOVERY_CYCLES` are valuable for separating front-end starvation from bad speculation and back-end underutilization.

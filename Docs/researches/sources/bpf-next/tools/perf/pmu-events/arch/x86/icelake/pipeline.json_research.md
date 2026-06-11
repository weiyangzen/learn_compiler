# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/icelake/pipeline.json

Source group: `group-004493-66af7ff00741`
Grouped report: `Docs/researches/groups/group-004493-66af7ff00741_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/icelake/pipeline.json`
- Purpose: the main Ice Lake core-pipeline PMU catalog, covering execution, retirement, speculation recovery, top-down slots, branch behavior, decoder utilization, LSD activity, memory blocking side effects, and uop flow.
- Important symbols: architectural clocks and retirement (`CPU_CLK_UNHALTED.*`, `INST_RETIRED.*`, `TOPDOWN.SLOTS`), speculation/recovery (`INT_MISC.*`, `MACHINE_CLEARS.*`, `BR_*` and `BR_MISP_*`), execution-pressure events (`EXE_ACTIVITY.*`, `RESOURCE_STALLS.*`, `RS_EVENTS.*`, `UOPS_DISPATCHED.*`, `UOPS_EXECUTED.*`, `UOPS_ISSUED.*`, `UOPS_RETIRED.*`), decode/fetch helpers (`INST_DECODED.DECODERS`, `UOPS_DECODED.DEC0`, `LSD.*`, `ILD_STALL.LCP`), and memory-side blockers (`LD_BLOCKS*`, `LOAD_HIT_PREFETCH.SWPF`).
- Dependencies: `icl-metrics.json` is built mostly on this file; several events also complement aliases or sibling definitions in `frontend.json` and `memory.json`.
- Integration role: foundational raw-event source for almost all top-down and IPC/CPI metrics. It defines the count domains that derived formulas must respect: per-thread, per-core, distributed-across-SMT, and fixed architectural counters.
- Risks: count-domain mismatches are the biggest hazard here. Many formulas only make sense because `TOPDOWN.SLOTS`, `CPU_CLK_UNHALTED.DISTRIBUTED`, `CPU_CLK_UNHALTED.THREAD`, and `UOPS_EXECUTED.CORE_*` each encode different sharing semantics. `Invert`, `CounterMask`, and `EdgeDetect` are also critical to exact behavior.
- Study notes: a useful mental model is the uop pipeline triplet: issue (`UOPS_ISSUED.*`), execute (`UOPS_EXECUTED.*`/`UOPS_DISPATCHED.*`), retire (`UOPS_RETIRED.*`). Around that, `INT_MISC` and `MACHINE_CLEARS` explain why useful work stopped, while `TOPDOWN.*` provides the normalized slot denominator.

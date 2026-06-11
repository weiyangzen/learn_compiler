# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/rocketlake/pipeline.json

Source group: `group-004515-fda8596730cb`
Grouped report: `Docs/researches/groups/group-004515-fda8596730cb_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/rocketlake/pipeline.json`
Purpose: main Rocket Lake core PMU catalog for execution pipeline, branching, retirement, clocking, stalls, decode, issue/execute/retire, topdown slots, and port utilization events.

Important symbols/configuration:
- Architectural/fixed-counter anchors: `INST_RETIRED.ANY`, `CPU_CLK_UNHALTED.THREAD`, `CPU_CLK_UNHALTED.REF_TSC`, `TOPDOWN.SLOTS`.
- Branch families: `BR_INST_RETIRED.*` and `BR_MISP_RETIRED.*` provide the raw inputs for branch mix and bad-speculation metrics.
- Stall/recovery families: `CYCLE_ACTIVITY.*`, `INT_MISC.*`, `MACHINE_CLEARS.*`, `RESOURCE_STALLS.*`, `RS_EVENTS.*`.
- Frontend/decode families: `ILD_STALL.LCP`, `INST_DECODED.DECODERS`, `LSD.*`.
- Backend/throughput families: `EXE_ACTIVITY.*`, `UOPS_DISPATCHED.PORT_*`, `UOPS_EXECUTED.*`, `UOPS_ISSUED.*`, `UOPS_RETIRED.*`.
- Raw perf config fields include `CounterMask`, `Invert`, and `EdgeDetect`, so many entries are filtered cycle conditions rather than simple event totals.

Dependencies/integration role:
- `rkl-metrics.json` is heavily built on this file; most `tma_*` expressions reference names defined here.
- This file is the core semantic layer that lets perf expose Rocket Lake-specific topdown and pipeline diagnostics without hardcoding event numbers in metric formulas.

Risks:
- Semantics vary by scope: some events are per-thread, some per-core, some fixed-counter only; mixing them incorrectly will skew ratios, especially under SMT.
- Several entries are aliases or near-duplicates (`INST_RETIRED.ANY` vs `ANY_P`, `CPU_CLK_UNHALTED.THREAD` vs `THREAD_P`, `ILD_STALL.LCP` aliasing `DECODE.LCP`).
- Counter constraints differ across entries (`0-3` vs `0-7` vs fixed counters), so large metric groups may multiplex or fail to schedule.
- Some formulas later depend on events not shown here; this file alone does not guarantee a closed metric universe.

Study notes:
- Read this as the raw event substrate for Rocket Lake topdown analysis.
- The most reusable “base” events for understanding later metrics are the clock events, branch retired/mispredict events, `TOPDOWN.SLOTS`, `CYCLE_ACTIVITY.*`, `UOPS_*`, and `INT_MISC.*`.

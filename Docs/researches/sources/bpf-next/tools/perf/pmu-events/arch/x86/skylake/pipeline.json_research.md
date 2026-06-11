# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/skylake/pipeline.json

Source group: `group-004524-aa90c33155b9`
Grouped report: `Docs/researches/groups/group-004524-aa90c33155b9_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/skylake/pipeline.json`
- Purpose: broad execution-pipeline catalog spanning branches, clocks, cycle-activity stalls, decoder/LSD behavior, machine clears, resource stalls, uop issue/execute/retire, and port utilization.
- Important symbols/configuration: major families include `ARITH.DIVIDER_ACTIVE`, `BR_INST_RETIRED.*`, `BR_MISP_*`, `CPU_CLK_*`, `CYCLE_ACTIVITY.*`, `EXE_ACTIVITY.*`, `ILD_STALL.LCP`, `INST_*`, `INT_MISC.*`, `LD_BLOCKS*`, `LSD.*`, `MACHINE_CLEARS.*`, `OTHER_ASSISTS.ANY`, `RESOURCE_STALLS.*`, `RS_EVENTS.*`, `UOPS_DISPATCHED_PORT.*`, `UOPS_EXECUTED.*`, `UOPS_ISSUED.*`, and `UOPS_RETIRED.*`.
- Dependencies: mixes fixed counters (`INST_RETIRED.ANY`, `CPU_CLK_UNHALTED.THREAD`, `CPU_CLK_UNHALTED.REF_TSC`) with generic counters. Some branch and retire events carry errata (`SKL091`, `SKL044`), and PEBS variants exist for retired branches and instructions.
- Integration role: this is the core execution-side event inventory. It provides the building blocks for CPI-style analysis, top-down retiring/bad-speculation/backend-bound breakdowns, branch quality, port pressure, and front-end/back-end handoff behavior.
- Risks: there are many aliases and near-aliases (`BR_INST_RETIRED.COND` vs `.CONDITIONAL`, multiple clock-event spellings, `LSD.CYCLES_4_UOPS` vs `.CYCLES_OK`). Counter semantics differ sharply between raw counts, per-cycle occupancy, thresholded cycles via `CounterMask`, and inverted conditions, so direct comparison across names is easy to botch.
- Study notes: organize by pipeline stage: clocks/instructions, speculation/clears, load/store blocking, front-end loop/decode side, execution-port utilization, then uop lifecycle (`ISSUED` -> `EXECUTED` -> `RETIRED`). This file is the best visible foundation for understanding Skylake top-down metric construction.

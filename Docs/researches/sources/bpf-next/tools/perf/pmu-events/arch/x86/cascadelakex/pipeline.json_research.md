# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/cascadelakex/pipeline.json

Source group: `group-004475-c8583343de85`
Grouped report: `Docs/researches/groups/group-004475-c8583343de85_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/cascadelakex/pipeline.json`
Purpose: main pipeline/performance event manifest for CascadelakeX core analysis. It defines architectural and model-specific PMU events for branch behavior, clocks, cache-miss activity, execution utilization, stalls, clears, uops, LSD, assists, and retirement.

Important symbols/configuration: records use the standard perf PMU JSON fields plus modifiers like `CounterMask`, `EdgeDetect`, `Invert`, `AnyThread`, `PEBS`, and `Errata`. Key event families:
- Branching: `BR_INST_RETIRED.*`, `BR_MISP_EXEC.*`, `BR_MISP_RETIRED.*`, with several PEBS-capable variants and `Errata: "SKL091"` on retired branch events.
- Clocks: `CPU_CLK_THREAD_UNHALTED.*`, `CPU_CLK_UNHALTED.*`, including fixed counters (`REF_TSC`, `THREAD`) and SMT-aware `*_ANY` forms.
- Cycle activity/stalls: `CYCLE_ACTIVITY.*`, `EXE_ACTIVITY.*`, `RESOURCE_STALLS.*`, `RS_EVENTS.*`, `INT_MISC.*`, `MACHINE_CLEARS.*`.
- Frontend/decode/loop: `ILD_STALL.LCP`, `INST_DECODED.DECODERS`, `LSD.*`.
- Memory blocking and forwarding: `LD_BLOCKS.*`, `LD_BLOCKS_PARTIAL.ADDRESS_ALIAS`, `LOAD_HIT_PRE.SW_PF`.
- Port/uop accounting: `UOPS_DISPATCHED_PORT.PORT_0`..`PORT_7`, `UOPS_EXECUTED.*`, `UOPS_ISSUED.*`, `UOPS_RETIRED.*`.
- Retirement/instruction count: fixed `INST_RETIRED.ANY`, programmable `INST_RETIRED.ANY_P`, `NOP`, `PREC_DIST`, `TOTAL_CYCLES_PS`.
Aliases are present, e.g. `BR_INST_RETIRED.COND` vs `...CONDITIONAL`, `LSD.CYCLES_4_UOPS` vs `LSD.CYCLES_OK`, `CPU_CLK_THREAD_UNHALTED.*` mirroring `CPU_CLK_UNHALTED.*`.

Dependencies/integration role: this file is core perf-event configuration for profiling, sampling, and derived metrics. Fixed-counter entries inform perf that some events bypass programmable counters. `PEBS` marks precise-sampling-capable events. `AnyThread`, `CounterMask`, `Invert`, and `EdgeDetect` alter hardware programming and are essential for higher-level TMA metrics and perf stat formulas. The errata annotations are important metadata for tooling or human interpretation.

Risks: alias duplication can cause confusion when selecting events or comparing reports. Errata-bearing events may be inaccurate under some conditions even when programmed correctly. Fixed-counter and programmable-counter variants with similar names (`INST_RETIRED.ANY` vs `ANY_P`, clock variants) can be mixed incorrectly in derived formulas. `CounterMask`/`Invert` events encode threshold or complement logic, so they are easy to misuse if treated as plain counters. Some descriptions note sampling caveats, e.g. `LOAD_HIT_PRE.SW_PF` can be polluted by locks, and `CPU_CLK_UNHALTED.REF_TSC` has sticky overflow behavior.

Study notes: organize this file by analysis domain, not by row order. The most reusable concepts are: fixed vs programmable counters; precise vs non-precise (`PEBS`) forms; SMT-aware `AnyThread` semantics; threshold/complement events using `CounterMask` plus `Invert`; and errata-tagged events that should be handled cautiously in research or tooling.

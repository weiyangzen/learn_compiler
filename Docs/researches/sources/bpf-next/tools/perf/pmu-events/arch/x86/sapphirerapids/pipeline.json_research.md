# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/sapphirerapids/pipeline.json

Source group: `group-004517-2f77bd2e931c`
Grouped report: `Docs/researches/groups/group-004517-2f77bd2e931c_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/sapphirerapids/pipeline.json`
- Purpose: broad execution-pipeline event catalog covering arithmetic unit busy time, assists, branch retire/mispredicts, clocks, cycle-activity, port utilization, instruction/uop flow, machine clears, load blocking, LSD, and top-down slot counters.
- Important symbols/config: architectural/fixed events like `INST_RETIRED.ANY`, `CPU_CLK_UNHALTED.THREAD`, `TOPDOWN.SLOTS`; execution families `EXE_ACTIVITY.*`, `UOPS_EXECUTED.*`, `UOPS_ISSUED.*`, `UOPS_RETIRED.*`, `UOPS_DISPATCHED.PORT_*`; control-flow families `BR_INST_RETIRED.*`, `BR_MISP_RETIRED.*`; recovery/clear families `INT_MISC.*`, `MACHINE_CLEARS.*`.
- Dependencies/integration: this is the backbone file for classic perf stat and top-down analysis; several events use fixed counters, some require `MSRIndex 0x3F7`, and some are explicitly deprecated aliases preserving compatibility (`ARITH.*DIVIDER_ACTIVE`, `RS_EMPTY.*`, `UOPS_*STALL_CYCLES`).
- Risks: many event names differ only by scope or encoding (`THREAD` vs `THREAD_P`, fixed vs programmable, per-thread vs per-core); top-down slot events on fixed counter 3 are central and easy to misuse if mixed with programmable equivalents; descriptions mix cycles, counts, slots, and sampled semantics.
- Study notes: learn this file as the “core PMU baseline”: clocks and retire first, then branches and clears, then execution/ports/uops, then top-down slots. The fixed-counter architectural events and `TOPDOWN.*` entries are the highest-priority anchors for understanding the rest.

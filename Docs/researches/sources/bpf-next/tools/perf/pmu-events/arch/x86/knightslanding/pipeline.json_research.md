# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/knightslanding/pipeline.json

Source group: `group-004505-2bf54da23371`
Grouped report: `Docs/researches/groups/group-004505-2bf54da23371_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/knightslanding/pipeline.json`
- Purpose: broad core-pipeline event set for branches, clocks, retired instructions/uops, machine clears, allocation stalls, recycle queue behavior, and reservation-station pressure.
- Important symbols/configuration: `BR_INST_RETIRED.*` (`0xC4`) and `BR_MISP_RETIRED.*` (`0xC5`) are `PEBS=1`; clocks include programmable `CPU_CLK_UNHALTED.{REF,THREAD_P}` and fixed `CPU_CLK_UNHALTED.{REF_TSC,THREAD}`; instruction retirement includes fixed `INST_RETIRED.ANY`, programmable `ANY_P`, and precise `ANY_PS` (`PEBS=2`, counter `0` only). Stall families include `NO_ALLOC_CYCLES.*`, `RS_FULL_STALL.*`, and `RECYCLEQ.*`; `UOPS_RETIRED.{ALL,MS}` provides uop-level retirement counts.
- Dependencies: tied directly to the `core` PMU counter layout from `counter.json`, especially the fixed counters and PEBS-capable programmable slots.
- Integration role: this is the central execution/pipeline measurement set and the basis for IPC/CPI, branch accuracy, front-end delivery issues, and backend resource stalls.
- Risks: fixed-counter aliases and programmable aliases overlap semantically, so tooling must avoid double-measuring the same concept. Precise events have stronger placement/collection constraints than the JSON structure alone shows. Stall events such as `NO_ALLOC_CYCLES.*` and `RS_FULL_STALL.*` are attribution aids, not complete causal explanations.
- Study notes: `INST_RETIRED` plus `CPU_CLK_UNHALTED` yields classic IPC/CPI views; `UOPS_RETIRED.ALL` vs `INST_RETIRED.*` exposes instruction complexity; `RECYCLEQ.*` highlights memory-operation replay/recycle behavior rather than simple cache miss counts.

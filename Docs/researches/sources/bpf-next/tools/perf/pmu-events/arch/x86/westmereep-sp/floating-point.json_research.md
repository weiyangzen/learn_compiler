# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/westmereep-sp/floating-point.json

Source group: `group-004533-63beb151277e`
Grouped report: `Docs/researches/groups/group-004533-63beb151277e_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/westmereep-sp/floating-point.json`
Visible payload matches the DP floating-point catalog: x87 assist events, FP/MMX transition counters, `FP_COMP_OPS_EXE.*`, and SIMD integer execution families. The same key fields matter here: `EventCode`, `UMask`, optional `PEBS=1`, and shared use of programmable counters `0-3`. Integration role is unchanged: named perf aliases for FP/SSE/MMX activity on the SP variant. Main risk is duplicated maintenance across DP/SP copies, since any correction to masks or descriptions has to stay synchronized.

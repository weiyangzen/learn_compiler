# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/meteorlake/floating-point.json

Source group: `group-004508-ee2e4bdab43b`
Grouped report: `Docs/researches/groups/group-004508-ee2e4bdab43b_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/meteorlake/floating-point.json`
- Purpose: Meteorlake floating-point/vector arithmetic PMU definitions covering divider use, assists, dispatched FP work, retired FP instruction mix, and flop accounting.
- Important symbols/config: `ARITH.FPDIV_ACTIVE` for atom/core, `ASSISTS.FP`, `ASSISTS.SSE_AVX_MIX`, `FP_ARITH_DISPATCHED.*` port aliases, `FP_ARITH_INST_RETIRED.*` width/type buckets, `FP_FLOPS_RETIRED.*`, `FP_INST_RETIRED.*`, `FP_VINT_UOPS_EXECUTED.STD`, `MACHINE_CLEARS.FP_ASSIST`, and `UOPS_RETIRED.FPDIV`.
- Dependencies/integration: core and atom use different event families for similar concepts; several `FP_ARITH_INST_RETIRED.*` descriptions explicitly require MXCSR `DAZ` and `FTZ` flags to be set for intended use.
- Risks: alias/deprecation pairs (`DP` vs `FP64`, `SP` vs `FP32`) and port-name aliases (`PORT_0` vs `V0`) can cause duplicate reporting; “flops” vs “instructions retired” vs “uops retired” are different measures and should not be mixed casually.
- Study notes: use retired-instruction buckets for width/mix analysis, divider/assist events for pathologies, and `FP_FLOPS_RETIRED.*` when operation-count weighting matters.

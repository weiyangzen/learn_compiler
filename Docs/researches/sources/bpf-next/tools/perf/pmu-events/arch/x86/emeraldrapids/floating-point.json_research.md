# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/emeraldrapids/floating-point.json

Source group: `group-004479-afb760e84d12`
Grouped report: `Docs/researches/groups/group-004479-afb760e84d12_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/emeraldrapids/floating-point.json`
- Purpose: raw Emerald Rapids floating-point PMU event definitions for divider activity, FP assists, FP dispatch ports, and retired FP arithmetic across scalar/vector widths and half/single/double precisions.
- Important symbols/configuration: entries define `EventCode`, `UMask`, allowed `Counter` set, and `SampleAfterValue`; some use `CounterMask` for cycle-activity style counting. Event families are `ARITH.FPDIV_ACTIVE`, `ASSISTS.FP`, `ASSISTS.SSE_AVX_MIX`, `FP_ARITH_DISPATCHED.{PORT_0,PORT_1,PORT_5,V0,V1,V2}`, `FP_ARITH_INST_RETIRED.*`, and `FP_ARITH_INST_RETIRED2.*`.
- Dependencies: `emr-metrics.json` consumes these events directly for metrics such as `tma_fp_divider`, `tma_fp_assists`, `tma_mixing_vectors`, `tma_info_core_fp_arith_utilization`, `tma_fp_scalar`, `tma_fp_vector`, `tma_fp_vector_{128b,256b,512b}`, `tma_info_system_gflops`, and several instruction-mix ratios.
- Integration role: this file is the low-level FP schema that gives metric formulas stable symbolic names instead of raw event encodings. Alias pairs like `PORT_0`/`V0`, `PORT_1`/`V1`, and `PORT_5`/`V2` preserve compatibility with different naming conventions.
- Risks: public descriptions repeatedly note FMA/DPP double counting, so “operation count” metrics are intentionally not pure instruction counts. Several events require MXCSR `DAZ`/`FTZ` to be set for correct accounting. Counter availability is limited to general-purpose counters `0-7`, so multiplexing pressure is likely when many FP and non-FP events are requested together.
- Study notes: `0xc7` is the main retired FP arithmetic event block, with width/precision distinguished by `UMask`; `0xcf` extends that for half-precision and complex-scalar-half forms. Distinguish “dispatch” events (where work issued) from “retired” events (what completed), because the metric layer uses both utilization and throughput views.

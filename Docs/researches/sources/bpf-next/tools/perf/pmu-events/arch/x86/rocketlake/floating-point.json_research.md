# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/rocketlake/floating-point.json

Source group: `group-004514-1ae6fd86c4f9`
Grouped report: `Docs/researches/groups/group-004514-1ae6fd86c4f9_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/rocketlake/floating-point.json`
- Purpose: Rocket Lake floating-point/FP-arithmetic event catalog, mostly centered on retired arithmetic instruction classes and FP assists.
- Important fields: `EventName`, `EventCode`, `UMask`, `Counter`, `SampleAfterValue`; descriptions encode semantic weighting such as FLOPs-per-instruction and cases where some instructions count twice.
- Notable symbol groups: `ASSISTS.FP` and `FP_ARITH_INST_RETIRED.*`, including scalar, vector-width-specific, and aggregate aliases like `4_FLOPS`, `8_FLOPS`, and `VECTOR`.
- Dependencies/configuration: descriptions repeatedly state that MXCSR `DAZ` and `FTZ` flags need to be set for the `FP_ARITH_INST_RETIRED.*` events, which is unusual because the requirement is documented in prose rather than a dedicated field.
- Integration role: specialized FP-performance catalog for perf on Rocket Lake, enabling flop-width and scalar/vector breakdowns from retired instruction classes.
- Risks: these are not simple instruction counts; many entries scale counts by elements or double-count fused operations, so metric consumers must not interpret raw counts as “instructions retired” without adjustment. Aggregate aliases overlap with width-specific events.
- Study notes: separate “instruction class counters” from “derived flop meaning.” `SCALAR`, `*_PACKED_*`, and `VECTOR` are overlapping views, not disjoint bins.

# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/skylake/floating-point.json

Source group: `group-004524-aa90c33155b9`
Grouped report: `Docs/researches/groups/group-004524-aa90c33155b9_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/skylake/floating-point.json`
- Purpose: defines retired floating-point arithmetic and FP-assist events for Skylake.
- Important symbols/configuration: the core family is `FP_ARITH_INST_RETIRED.*` on `EventCode 0xC7`, split by scalar/vector width and element type (`SCALAR_*`, `128B_*`, `256B_*`, `VECTOR`, `4_FLOPS`). `FP_ASSIST.ANY` on `0xCA` captures assist cycles. Descriptions explicitly note DAZ/FTZ requirements in MXCSR.
- Dependencies: all events use generic counters `0,1,2,3`. Correct interpretation depends on SIMD width, instruction class, and MXCSR state, because some instructions count once and DPP/FMA-class instructions count twice.
- Integration role: these are the source events for FLOP-oriented metrics, FP scalar vs vector splits, and assist diagnostics. `metricgroups.json` names such as `Flops`, `FpScalar`, and `FpVector` likely group metrics built from this namespace.
- Risks: counts are not raw operation counts unless the consumer accounts for width and double-counting rules. `VECTOR` and `4_FLOPS` are aggregate-style selectors and can overlap conceptually with more specific subevents.
- Study notes: treat the descriptions as part of the ABI: they define what a “count” means for each width/type. For performance analysis, `FP_ASSIST.ANY` is the anomaly detector; the `FP_ARITH_INST_RETIRED.*` family is the volume classifier.

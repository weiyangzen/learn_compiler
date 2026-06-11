# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/skylakex/floating-point.json

Source group: `group-004525-9f3e5907d646`
Grouped report: `Docs/researches/groups/group-004525-9f3e5907d646_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/skylakex/floating-point.json`
- Purpose: Skylake-X floating-point retired-instruction and FP-assist event definitions, with precision and vector-width breakdowns.
- Important fields: `EventName`, `EventCode`, `UMask`, `PublicDescription`, and `SampleAfterValue`. `FP_ASSIST.ANY` also uses `CounterMask` semantics because it counts cycles with assists.
- Key symbols/configuration: `FP_ARITH_INST_RETIRED.*` is split by scalar/vector and by width (`128B`, `256B`, `512B`) and precision (`SINGLE`, `DOUBLE`), plus mixed aggregate buckets like `4_FLOPS`, `8_FLOPS`, `SCALAR`, and `VECTOR`.
- Dependencies: these events are the raw basis for FLOP rates, FP mix, vector-width mix, and assist-related bottleneck metrics. Several descriptions explicitly state DAZ/FTZ in `MXCSR` must be set for intended behavior.
- Integration role: this file provides the architectural FP accounting layer that higher-level metrics can use without embedding width/precision math themselves.
- Risks: many counters intentionally count operations, not instructions, and some count twice for DPP and FM(N)ADD/SUB. Aggregates like `VECTOR`, `4_FLOPS`, and `8_FLOPS` overlap with width-specific leaves, so they are not safe to sum blindly. `FP_ASSIST.ANY` is cycle-based, not retired-op based.
- Study notes: use width-specific events for exact mix studies and aggregate events for quick throughput estimates. Always normalize with the double-counting rules in mind, especially when comparing scalar versus vectorized code paths.

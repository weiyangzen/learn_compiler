# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwell/floating-point.json

Source group: `group-004465-d798b3b51185`
Grouped report: `Docs/researches/groups/group-004465-d798b3b51185_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwell/floating-point.json`
- Purpose: raw floating-point and SIMD-related event definitions for Broadwell, centered on retired FP arithmetic classes, FP assists, move elimination, AVX/SSE transition assists, and SIMD PRF dispatch cancellations.
- Important symbols/configuration:
  - Main arithmetic family: `FP_ARITH_INST_RETIRED.*` for scalar, vector, width-specific, precision-specific, and aggregate subevents.
  - Assist family: `FP_ASSIST.*` for SIMD/x87 input/output assist cases.
  - Misc behavior events: `MOVE_ELIMINATION.SIMD_*`, `OTHER_ASSISTS.AVX_TO_SSE`, `OTHER_ASSISTS.SSE_TO_AVX`, `UOP_DISPATCHES_CANCELLED.SIMD_PRF`.
- Dependencies/integration:
  - `bdw-metrics.json` directly consumes `FP_ARITH_INST_RETIRED.SCALAR`, `.VECTOR`, `.128B_PACKED_*`, `.256B_PACKED_*`, and scalar precision events for TMA FP metrics and flop rates.
  - The metrics file also references some assist-related symbols not present in this subset, so this file is only part of the FP event surface.
- Risks:
  - Descriptions repeatedly note intentional double-counting for DPP/FMA-style instructions, so these are not simple instruction counters.
  - Several public descriptions require DAZ/FTZ MXCSR settings for correct use; results are configuration-sensitive.
  - `OTHER_ASSISTS.*` transition events carry `BDM30` errata.
- Study notes: treat these events as semantic FP workload classifiers, not just performance counters. Width and scalar/vector splits are especially important because the metric layer converts them into utilization and GFLOPS estimates.

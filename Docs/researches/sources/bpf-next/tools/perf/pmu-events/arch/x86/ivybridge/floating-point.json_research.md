# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/ivybridge/floating-point.json

Source group: `group-004497-e324b01994a1`
Grouped report: `Docs/researches/groups/group-004497-e324b01994a1_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/ivybridge/floating-point.json`
- Purpose: Ivy Bridge floating-point and vector-assist event catalog covering FP assists, FP compute mix, AVX/SSE transition assists, and SIMD move elimination.
- Important symbols/config: core families are `FP_ASSIST.*`, `FP_COMP_OPS_EXE.*`, `OTHER_ASSISTS.*`, `SIMD_FP_256.*`, and `MOVE_ELIMINATION.*`. The file encodes both scalar/vector mix and penalty conditions like AVX-SSE transitions.
- Dependencies: these events are later consumed heavily by `ivb-metrics.json`, especially for `tma_fp_*`, `tma_assists`, `tma_x87_use`, and compute-port utilization reasoning.
- Integration role: provides the raw PMU basis for perf’s FP-flop and heavy-operation analysis on Ivy Bridge.
- Risks: several events count executed or issued uops rather than architectural instructions, so naïve FLOP or instruction-rate interpretation can overcount. `OTHER_ASSISTS.*` events are especially easy to misuse as throughput counters when they are really pathology indicators.
- Study notes: distinguish three layers: assists/pathologies, scalar-vs-packed SSE/x87 execution, and 256-bit AVX execution. That split matches how the later metrics derive “FP arithmetic” versus “assists” versus “vector width” usage.

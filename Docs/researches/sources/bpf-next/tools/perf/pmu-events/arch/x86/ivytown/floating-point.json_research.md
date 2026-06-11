# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/ivytown/floating-point.json

Source group: `group-004498-5d7a2848e70c`
Grouped report: `Docs/researches/groups/group-004498-5d7a2848e70c_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/ivytown/floating-point.json`
- Purpose: Ivytown FP/SIMD event catalog for assists, scalar/vector FP compute issue, AVX transition assists, and SIMD move elimination.
- Important symbols/configuration: event families include `FP_ASSIST.*`, `FP_COMP_OPS_EXE.*`, `SIMD_FP_256.*`, `MOVE_ELIMINATION.SIMD_*`, and `OTHER_ASSISTS.AVX_*`; 128-bit SSE/AVX and 256-bit SIMD are encoded separately.
- Dependencies: `ivt-metrics.json` uses these events for FP arithmetic share, scalar/vector mix, vector width mix, x87 approximation, and GFLOPS.
- Integration role: this file provides the raw FP execution and penalty signals needed to distinguish actual floating-point work from vector-transition or denormal-assist overhead.
- Risks: event descriptions say “issued this cycle” while some derived metrics talk about retired behavior; mixing count-domain assumptions can skew ratios.
- Study notes: the split between `FP_COMP_OPS_EXE.*` and `SIMD_FP_256.*` is the key architectural distinction for 128-bit vs 256-bit vector accounting.

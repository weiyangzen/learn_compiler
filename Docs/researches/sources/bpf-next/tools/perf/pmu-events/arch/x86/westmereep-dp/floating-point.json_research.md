# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/westmereep-dp/floating-point.json

Source group: `group-004533-63beb151277e`
Grouped report: `Docs/researches/groups/group-004533-63beb151277e_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/westmereep-dp/floating-point.json`
Declarative PMU catalog for WestmereEP-DP floating-point, MMX, SSE, and SIMD-integer execution activity. The main symbol families are `FP_ASSIST.*` (`EventCode 0xF7`, `PEBS=1`), `FP_COMP_OPS_EXE.*` (`0x10` with UMask-selected subtypes), `FP_MMX_TRANS.*` (`0xCC`), and `SIMD_INT_128.*` / `SIMD_INT_64.*` (`0x12` / `0xFD`). It depends on perf’s JSON event parser plus Westmere counter semantics such as programmable counters `0-3`, `UMask`, and optional PEBS handling; integration-wise this is the category file perf can expose as named aliases for FP-heavy profiling. Risk is mostly copy/paste drift across dense UMask families and user confusion between executed-uop counters and precise assist counters; study it as a map from instruction domain to event/UMask encoding.

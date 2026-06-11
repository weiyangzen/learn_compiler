# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/nehalemep/floating-point.json

Source group: `group-004511-8a197fe4d08f`
Grouped report: `Docs/researches/groups/group-004511-8a197fe4d08f_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/nehalemep/floating-point.json`
Purpose: Nehalem-EP floating-point and SIMD execution event catalog.

Important symbols/configuration: includes precise FP assist events (`FP_ASSIST.*` with `PEBS: "1"`), FP/MMX transition events (`FP_MMX_TRANS.*`), scalar/vector floating-point execution classes (`FP_COMP_OPS_EXE.*`), and SIMD integer operation families for 64-bit and 128-bit forms (`SIMD_INT_64.*`, `SIMD_INT_128.*`). Most entries are standard counter events on `0,1,2,3`.

Dependencies/integration role: provides the FP/SIMD execution lens missing from the cache/front-end files, useful for workload classification and assist diagnosis.

Risks: naming mixes datatype width, instruction family, and operation class; `SSE_FP`, `SSE_SINGLE_PRECISION`, and `SSE_DOUBLE_PRECISION` are related but not interchangeable. Assist events are precise while most execution counters are not, so sampling expectations differ.

Study notes: read by three layers: assists, domain transitions, and execution mix. The packed/scalar and width splits are the key organizing dimensions.

# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/nehalemex/floating-point.json

Source group: `group-004512-1ab143f3481b`
Grouped report: `Docs/researches/groups/group-004512-1ab143f3481b_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/nehalemex/floating-point.json`
Defines Nehalem EX floating-point and SIMD integer execution events. It includes x87 assist PEBS events (`FP_ASSIST.*`), computational-op families (`FP_COMP_OPS_EXE.*`), FP/MMX transition events, and SIMD integer operation categories split into 128-bit and 64-bit groups.

Important symbols are `FP_ASSIST.*`, `FP_COMP_OPS_EXE.*`, `FP_MMX_TRANS.*`, `SIMD_INT_128.*`, and `SIMD_INT_64.*`. Most events are standard `EventCode` + `UMask` pairs on counters `0-3`; only the assist events carry `PEBS`.

Integration role: a focused numeric-execution event catalog for Nehalem EX, complementing the broader pipeline retire/uop events. Dependencies are limited to the shared JSON schema and hardware interpretation of the FP/SIMD encodings.

Risks: category boundaries are semantic rather than structural, so consumers must not assume `FP_*` and `SIMD_*` events are directly comparable. Study note: this file is best read as workload characterization data, especially for distinguishing x87, MMX, SSE FP, and packed/scalar integer SIMD behavior.

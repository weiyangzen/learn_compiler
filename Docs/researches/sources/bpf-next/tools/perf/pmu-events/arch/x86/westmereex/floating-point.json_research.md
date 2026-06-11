# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/westmereex/floating-point.json

Source group: `group-004534-c4f6c9caadac`
Grouped report: `Docs/researches/groups/group-004534-c4f6c9caadac_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/westmereex/floating-point.json`
- Purpose: Westmere-EX floating-point, MMX, SSE, and SIMD-integer event definitions.
- Important symbols/config: `FP_ASSIST.*` tracks x87 assists and is PEBS-capable; `FP_COMP_OPS_EXE.*` classifies executed computational FP/MMX/SSE uops; `FP_MMX_TRANS.*` measures domain transitions; `SIMD_INT_128.*` and `SIMD_INT_64.*` split integer SIMD activity by operation class such as `PACKED_ARITH`, `PACKED_MPY`, and `SHUFFLE_MOVE`.
- Dependencies/integration role: consumed by perf to expose instruction-mix and numeric-pipeline counters for this microarchitecture. All events target generic counters `0-3`.
- Risks: names describe uops/operation classes, not necessarily architected instructions, so derived “instruction mix” conclusions can be misleading. Only the assist family is marked PEBS here, so precision expectations differ across seemingly related events.
- Study notes: this file is useful for differentiating x87/MMX/SSE execution domains and for spotting expensive legacy transitions (`FP_MMX_TRANS`) that can indicate old codegen or ABI boundary issues.

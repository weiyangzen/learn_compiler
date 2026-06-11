# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/haswell/floating-point.json

Source group: `group-004488-e2e8bdb0b80a`
Grouped report: `Docs/researches/groups/group-004488-e2e8bdb0b80a_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/haswell/floating-point.json`
- Purpose: Haswell floating-point/vector PMU definitions for AVX instruction usage, FP assists, SIMD move elimination, and AVX/SSE transition assists.
- Important schema/symbols: events use standard `EventCode`/`UMask` plus `CounterMask` for cycle-style assist counting and `Errata` where semantics are qualified.
- Notable content groups: `AVX_INSTS.ALL`, `FP_ASSIST.*`, `MOVE_ELIMINATION.SIMD_*`, and `OTHER_ASSISTS.AVX_TO_SSE` / `SSE_TO_AVX`.
- Dependencies/integration role: perf consumes this as the symbolic event table for Haswell FP/vector analysis.
- Risks: `AVX_INSTS.ALL` is explicitly approximate and may include non-AVX instructions with 256-bit behavior; transition-assist events have errata; assist events mix count semantics and cycle semantics depending on `CounterMask`.
- Study notes: this file is narrow and high-signal for diagnosing vectorization side effects, denorm/assist costs, and transition penalties; the move-elimination pair is useful as a before/after optimization check.

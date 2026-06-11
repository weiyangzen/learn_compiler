# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/jaketown/floating-point.json

Source group: `group-004502-a842c485e8e1`
Grouped report: `Docs/researches/groups/group-004502-a842c485e8e1_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/jaketown/floating-point.json`
- Purpose: defines Jaketown core FP/SIMD execution and assist events, including x87/SSE/AVX computational mix and costly transition/assist cases.
- Important symbols/configuration: main families are `FP_ASSIST.*`, `FP_COMP_OPS_EXE.*`, `OTHER_ASSISTS.*`, and `SIMD_FP_256.*`. `CounterMask=1` on `FP_ASSIST.ANY` makes it cycle-oriented, while the computational events are throughput-style uop counts.
- Dependencies/integration: standard core PMU event format; later metric formulas reference these names directly, especially `FP_COMP_OPS_EXE.*` and `SIMD_FP_256.*` for flop and FP-mix estimates.
- Integration role: provides the raw inputs for identifying denormal/assist pathologies, AVX-SSE transition penalties, and the scalar-versus-vector composition used in topdown/HPC metrics.
- Risks: the file counts executed FP computational uops, not architectural floating-point instructions, so downstream metrics may overcount fused or packed work. The distinction between assist counts and assist cycles is also important for diagnosis.
- Study notes: separate “work done” (`FP_COMP_OPS_EXE`, `SIMD_FP_256`) from “pain paid” (`FP_ASSIST`, `OTHER_ASSISTS`). `OTHER_ASSISTS.AVX_TO_SSE` and `SSE_TO_AVX` are particularly useful when code mixes vector widths poorly.

# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/sandybridge/floating-point.json

Source group: `group-004516-945d6b1e72ab`
Grouped report: `Docs/researches/groups/group-004516-945d6b1e72ab_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/sandybridge/floating-point.json`
- Purpose: catalogs floating-point/SIMD execution and assist events for Sandy Bridge, including x87, SSE, AVX-128, AVX-256, and transition penalties.
- Important symbols/config: `FP_ASSIST.*` captures exceptional assists; `FP_COMP_OPS_EXE.*` and `SIMD_FP_256.*` approximate FP work mix; `OTHER_ASSISTS.AVX_TO_SSE` and `SSE_TO_AVX` expose expensive vector-mode transitions.
- Dependencies/integration: feeds perf event lookup and several derived metrics in `snb-metrics.json` such as `tma_fp_scalar`, `tma_fp_vector`, and `tma_x87_use`.
- Risks/study notes: these are issued/executed-uop style events, not pure retired instruction counts, so they are approximate inputs to workload characterization. Pay attention to vector width split: 128-bit work is under `FP_COMP_OPS_EXE.*`, 256-bit under `SIMD_FP_256.*`.

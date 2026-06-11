# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwellx/floating-point.json

Source group: `group-004470-8a529cd73520`
Grouped report: `Docs/researches/groups/group-004470-8a529cd73520_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwellx/floating-point.json`
Purpose: Raw floating-point and SIMD-related event definitions for retired FP arithmetic, FP assists, SIMD move elimination, AVX/SSE transition assists, and SIMD PRF pressure.

Important symbols/configuration:
- Main arithmetic family: `FP_ARITH_INST_RETIRED.*` split by scalar/vector width and precision.
- Composite aliases exist, e.g. `4_FLOPS`, `DOUBLE`, `PACKED`, `SINGLE`, `VECTOR`.
- Assist/transition events: `FP_ASSIST.*`, `OTHER_ASSISTS.AVX_TO_SSE`, `OTHER_ASSISTS.SSE_TO_AVX`.
- Backend pressure event: `UOP_DISPATCHES_CANCELLED.SIMD_PRF`.
- Public descriptions repeatedly note DAZ/FTZ requirements in MXCSR for correct event use.

Dependencies:
- `bdx-metrics.json` uses these for `tma_fp_*`, `tma_x87_use`, `tma_assists`, `tma_info_core_flopc`, and `tma_info_system_gflops`.

Integration role:
- Provides the low-level FP execution/retirement signals needed for HPC and instruction-mix metrics.
- Lets higher-level metrics distinguish scalar vs vector width and detect penalty modes like AVX/SSE transitions.

Risks:
- Counts intentionally overcount in FMA/DPP cases; many descriptions state double-counting behavior.
- MXCSR DAZ/FTZ dependence means counts can be configuration-sensitive.
- Errata on transition assists (`BDM30`) affects any metric or study using those events.

Study notes:
- The file mixes “instruction counts” and “operation-ish counts”; do not treat every retired event as one FLOP.
- `VECTOR`/`PACKED` are umbrella events, while 128b/256b entries are better for width-specific analysis.

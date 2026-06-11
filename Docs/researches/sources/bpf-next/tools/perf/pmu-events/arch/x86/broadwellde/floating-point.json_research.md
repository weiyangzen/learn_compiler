# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwellde/floating-point.json

Source group: `group-004467-c3a997a3cd64`
Grouped report: `Docs/researches/groups/group-004467-c3a997a3cd64_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwellde/floating-point.json`
- Purpose: defines retired FP arithmetic, FP assist, AVX/SSE transition, SIMD move elimination, and SIMD PRF pressure events.
- Important fields: standard event selector fields plus `Errata`, `PEBS`, and detailed public descriptions about how operations are counted.
- Key symbols/configuration: `FP_ARITH_INST_RETIRED.*` splits scalar/vector and width-specific counts; `FP_ASSIST.*` captures x87/SIMD assist classes; `OTHER_ASSISTS.AVX_TO_SSE` and `.SSE_TO_AVX` expose transition penalties; `UOP_DISPATCHES_CANCELLED.SIMD_PRF` targets vector register-file pressure.
- Dependencies: `bdwde-metrics.json` builds FP utilization, FLOP rate, instruction-mix, x87-use, and assist-derived heavy-operation metrics from these names.
- Integration role: converts ISA-level FP behavior into countable PMU events, especially for TMA FP and HPC-oriented summaries.
- Risks: descriptions explicitly note double-counting for DPP/FMA-style instructions; DAZ/FTZ MXCSR configuration affects validity for several FP arithmetic events; transition events also have errata (`BDM30`).

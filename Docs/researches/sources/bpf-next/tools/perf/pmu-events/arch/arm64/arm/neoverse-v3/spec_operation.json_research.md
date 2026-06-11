# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v3/spec_operation.json

Source group: `group-004449-fbda0b8ee188`
Grouped report: `Docs/researches/groups/group-004449-fbda0b8ee188_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v3/spec_operation.json`
This is the Neoverse V3 speculative-operation catalog, covering branches, loads/stores, integer/FP/SIMD classes, atomics, barriers, and prefetches. Important symbols include `INST_SPEC`, `OP_SPEC`, `LD_SPEC`, `ST_SPEC`, `DP_SPEC`, `ASE_SPEC`, `VFP_SPEC`, `CRYPTO_SPEC`, and control-flow subsets like `BR_IMMED_SPEC`; these feed operation-mix and bad-speculation metrics. It integrates as the speculative-side execution taxonomy, and the key risk is conflating speculative execution counts with retired instruction behavior, especially for mispredicted or squashed work.

# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a53/pipeline.json

Source group: `group-004447-e2698ea26466`
Grouped report: `Docs/researches/groups/group-004447-e2698ea26466_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a53/pipeline.json`
A53 pipeline diagnostics focus on store-buffer-full and frontend/backend dependency stalls (`IC_DEP_STALL`, `IUTLB_DEP_STALL`, `AGU_DEP_STALL`, SIMD/load/store dependency stalls). These are manual-analysis counters rather than a formal metric hierarchy.

# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a510/pipeline.json

Source group: `group-004447-e2698ea26466`
Grouped report: `Docs/researches/groups/group-004447-e2698ea26466_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a510/pipeline.json`
Pipeline file combines architectural stall aliases with detailed frontend/backend stall-cause counters (`STALL_FRONTEND_CACHE/TLB/PDERR`, various interlock and load/store/TLB hazards, slot-loss counter). It is well-suited for topdown-style custom analysis; visible risk is semantic complexity around whether counts are cycles or slots.

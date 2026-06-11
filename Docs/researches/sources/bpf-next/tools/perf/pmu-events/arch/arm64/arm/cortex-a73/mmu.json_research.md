# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a73/mmu.json

Source group: `group-004447-e2698ea26466`
Grouped report: `Docs/researches/groups/group-004447-e2698ea26466_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a73/mmu.json`
Custom A73 MMU file counts duration of translation table walks by stage and requester (`LSU`, instruction side, preload, CP15). These are latency-accumulation counters rather than simple event counts, so unit interpretation matters.

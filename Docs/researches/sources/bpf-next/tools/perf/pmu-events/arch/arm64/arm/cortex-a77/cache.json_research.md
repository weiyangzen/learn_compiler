# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a77/cache.json

Source group: `group-004448-930e956bbce4`
Grouped report: `Docs/researches/groups/group-004448-930e956bbce4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a77/cache.json`
Purpose: A77 cache/TLB/LL-cache event inventory. It includes the same broad hierarchy as A76, from `L1I_CACHE_REFILL` through `L3D_CACHE_RD`, with per-access and refill subvariants. Integration role is to populate perf’s cache event namespace for this CPU; risk is complete dependence on architectural names because this file contains no descriptions.

# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n3/l1d_cache.json

Source group: `group-004448-930e956bbce4`
Grouped report: `Docs/researches/groups/group-004448-930e956bbce4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n3/l1d_cache.json`
Purpose: N3 L1D cache file with prefetch/demand refinements. New important symbols are `L1D_CACHE_RW`, `L1D_CACHE_HWPRF`, and `L1D_CACHE_REFILL_HWPRF`, which separate demand load/store from hardware-prefetch traffic. Integration supports prefetch-awareness in L1 analysis; study note is that unlike N2-v2, this visible file omits explicit `L1D_CACHE_REFILL_RD/WR` entries.

# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/monaka/l3_cache.json

Source group: `group-004450-f117fa72ce9f`
Grouped report: `Docs/researches/groups/group-004450-f117fa72ce9f_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/monaka/l3_cache.json`
Defines Monaka L3/LL behavior and locality decomposition, including `L2D_CACHE_REFILL_L3D_CACHE`, explicit L3 hit/miss families, demand vs prefetch variants, `PFTGT_HIT`, and local/remote socket or NUMA-source buckets. This is the key file for last-level access source attribution and for Monaka’s `LL_CACHE*` aliases. Risks are explicitly documented in the file itself: several L3 miss/hit counters “may count inaccurately,” so they should be treated as directional rather than exact.

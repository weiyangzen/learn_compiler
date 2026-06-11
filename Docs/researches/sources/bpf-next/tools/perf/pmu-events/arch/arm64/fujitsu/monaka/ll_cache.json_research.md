# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/monaka/ll_cache.json

Source group: `group-004450-f117fa72ce9f`
Grouped report: `Docs/researches/groups/group-004450-f117fa72ce9f_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/monaka/ll_cache.json`
Provides thin architected aliases `LL_CACHE_RD` and `LL_CACHE_MISS_RD` using the Monaka L3 semantics. Its role is compatibility with generic “last-level cache” tooling while delegating real meaning to sibling `l3_cache.json`. Risk is inherited ambiguity: any inaccuracy or scope caveat on Monaka’s L3 counters propagates here.

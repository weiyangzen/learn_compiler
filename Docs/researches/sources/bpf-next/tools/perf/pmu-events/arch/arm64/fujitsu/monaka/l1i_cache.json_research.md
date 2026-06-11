# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/monaka/l1i_cache.json

Source group: `group-004450-f117fa72ce9f`
Grouped report: `Docs/researches/groups/group-004450-f117fa72ce9f_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/monaka/l1i_cache.json`
Defines Monaka L1I cache coverage with architected aliases plus raw demand read and demand-refill events (`L1I_CACHE_DM_RD`, `L1I_CACHE_REFILL_DM_RD`). Its role is instruction-fetch-side cache effectiveness and front-end latency analysis, while still fitting the standard ARM event namespace. Risk is that software-prefetch and hardware-prefetch behavior is mostly expressed through aliases, so the concrete raw breakdown is thinner than on the data side.

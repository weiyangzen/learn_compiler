# Research: sources/bpf-next/arch/s390/include/asm/cache.h

Source group: `group-000864-627d92b06490`
Grouped report: `Docs/researches/groups/group-000864-627d92b06490_research.md`

## `sources/bpf-next/arch/s390/include/asm/cache.h`
Purpose/role: defines cacheline size, skb pad, and `__read_mostly` placement for s390. The notable constants are `L1_CACHE_BYTES = 256` and `L1_CACHE_SHIFT = 8`.

Integration/study notes: these values shape alignment and cache-aware layout decisions across the architecture; `__read_mostly` maps to the standard `.data..read_mostly` section.

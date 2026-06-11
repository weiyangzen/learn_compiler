# Research: sources/bpf-next/mm/mmzone.c

Source group: `group-004011-d38a90c8496a`
Grouped report: `Docs/researches/groups/group-004011-d38a90c8496a_research.md`

## `sources/bpf-next/mm/mmzone.c`
- Purpose: small zone/node iteration helpers plus `lruvec` initialization and NUMA-balancing folio cpupid exchange.
- Important symbols/config: `first_online_pgdat()`, `next_online_pgdat()`, `next_zone()`, `__next_zones_zonelist()`, `lruvec_init()`, `folio_xchg_last_cpupid()` under `CONFIG_NUMA_BALANCING && !LAST_CPUPID_NOT_IN_PAGE_FLAGS`.
- Key dependencies: node/zone topology macros, zonelist helpers, zswap/lru_gen init, page-flag bitfields for `LAST_CPUPID`.
- Integration role: utility layer used broadly by allocator and reclaim code; `lruvec_init()` establishes per-node/per-memcg reclaim structures.
- Risks: low algorithmic complexity here, but `folio_xchg_last_cpupid()` is lockless bitfield manipulation on page flags, so flag layout assumptions matter.
- Study notes: this file is mostly foundational helpers, not policy. The notable behavior is that `LRU_UNEVICTABLE` list head is deliberately poisoned after size accounting init.

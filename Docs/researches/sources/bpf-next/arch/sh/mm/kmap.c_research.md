# Research: sources/bpf-next/arch/sh/mm/kmap.c

Source group: `group-000883-6d54a3331d84`
Grouped report: `Docs/researches/groups/group-000883-6d54a3331d84_research.md`

## `sources/bpf-next/arch/sh/mm/kmap.c`
- Purpose: coherent colored kmap support for alias-sensitive caches.
- Important symbols: cached `kmap_coherent_pte`, `kmap_coherent()`, `kunmap_coherent()`.
- Dependencies/integration: fixmap-based mapping indexed by page color and CPU, used by cache/user-page copy paths when alias cleanliness matters.
- Risks/study notes: requires `PG_dcache_clean` invariant from caller; `kunmap_coherent()` always purges the region before clearing PTE, which is expensive but keeps coherence simple.

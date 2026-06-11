# Research: sources/bpf-next/mm/zswap.c

Source group: `group-004023-c8b4e7d6235a`
Grouped report: `Docs/researches/groups/group-004023-c8b4e7d6235a_research.md`

## `sources/bpf-next/mm/zswap.c`
- Purpose: compressed swap cache that stores swapped pages in zsmalloc pools using per-CPU async-compression contexts; central pieces are `struct zswap_pool`, `struct zswap_entry`, `zswap_store()`, `zswap_load()`, `zswap_writeback_entry()`, pool limit checks, and the global LRU/shrinker.
- Integration: uses zsmalloc for storage, xarrays keyed by swap offset for lookup, `crypto_acomp` for compression, memcg/objcg charging for accounting, and a workqueue-driven shrink path to resume swap writeback when the pool is full.
- Risks/study notes: publication order between xarray insertion and LRU addition matters for reclaim safety; pool replacement via module params is refcount/RCU-heavy; large folio swapin is explicitly unsupported; store failure must invalidate stale tree entries to avoid old compressed data overwriting newer swap contents.

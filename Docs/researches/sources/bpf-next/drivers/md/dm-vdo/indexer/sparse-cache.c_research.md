# Research: sources/bpf-next/drivers/md/dm-vdo/indexer/sparse-cache.c

Source group: `group-002087-5c6436b24533`
Grouped report: `Docs/researches/groups/group-002087-5c6436b24533_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/indexer/sparse-cache.c`
- Purpose: lock-minimized cache of full sparse chapter indexes, coordinated across zones by barrier requests so read-side membership checks stay synchronization-free between updates.
- Dependencies and integration: ties together `index.c` triage/barrier flow, `chapter-index` search, `volume` cached pages, and `index-page-map` lookup. Core pieces are `struct sparse_cache`, per-zone `search_list`, dual `threads_barrier`s, `uds_update_sparse_cache()`, `uds_sparse_cache_contains()`, and `uds_search_sparse_cache()`.
- Risks/study notes: correctness depends on the invariant that cache membership never changes outside coordinated updates; stale-but-member chapters can be skipped for search via `skip_search` without violating that invariant. Zone zero is special for cache replacement and miss accounting, so audit that captain role and barrier pairing first.

# Research: sources/bpf-next/drivers/md/dm-vdo/indexer/volume.h

Source group: `group-002088-dea1fb549f9f`
Grouped report: `Docs/researches/groups/group-002088-dea1fb549f9f_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/indexer/volume.h`
- Purpose: public interface and data-model definitions for the index volume subsystem.
- Important symbols/config:
  - `enum index_lookup_mode`: normal lookup vs rebuild-optimized lookup.
  - Core structs: `queued_read`, `search_pending_counter`, `cached_page`, `page_cache`, `volume`.
  - `page_cache` exposes fixed metadata (`zone_count`, `indexable_pages`, `cache_slots`, `index`, `cache`, queue state) plus an `atomic64_t clock` for LRU-ish recency.
- Dependencies/integration:
  - Pulls in bufio, geometry, index layout/page-map, radix sorter, sparse cache, thread/condvar support.
  - Exported APIs cover construction/destruction, storage replacement, rebuild discovery, cache-backed searches, chapter write/read/prefetch, and chapter invalidation.
- Risks:
  - `cache_slots` and `index` are `u16`, so callers rely on the `.c` file’s hard limit enforcement.
  - `cached_page.index_page` is only meaningful for index pages; misuse on record pages would be silent.
- Study notes:
  - `volume.cache_size` is accumulated across page cache and optional sparse cache.
  - Reader threads are internal to the volume and coordinated with `read_threads_mutex` plus two condition variables.

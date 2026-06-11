# Research: sources/bpf-next/drivers/md/dm-pcache/cache.c

Source group: `group-002080-9bacbc7e24f8`
Grouped report: `Docs/researches/groups/group-002080-9bacbc7e24f8_research.md`

## `sources/bpf-next/drivers/md/dm-pcache/cache.c`
- Purpose: high-level pcache cache lifecycle and durable cache-control metadata management.
- Important symbols: global `key_cache`; persistent metadata helpers `cache_info_write()`, `cache_info_init()`, `cache_pos_encode()/decode()`; startup path `pcache_cache_start()`; teardown `pcache_cache_stop()`.
- Behavior/integration: initializes segment array/bitmap, cache info, head/tail positions, request-key trees, replay, writeback, and GC scheduling. Metadata is persisted using sequence+CRC journals over `PCACHE_META_INDEX_MAX` slots and flushed with `memcpy_flushcache()` + `pmem_wmb()`.
- Risks/study notes: persistence model is append/update-on-pmem, not block-IO journaling. Versioning is implicit through latest-seq lookup, so replay correctness depends on CRC and sequence monotonicity. Good study order: `cache_info_init`, `cache_tail_init`, `cache_segs_init`, then request-key initialization and replay.

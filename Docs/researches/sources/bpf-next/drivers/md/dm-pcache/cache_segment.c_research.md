# Research: sources/bpf-next/drivers/md/dm-pcache/cache_segment.c

Source group: `group-002081-1d590928dffd`
Grouped report: `Docs/researches/groups/group-002081-1d590928dffd_research.md`

## `sources/bpf-next/drivers/md/dm-pcache/cache_segment.c`
- Purpose: manages per-segment persistent metadata for `dm-pcache` cache segments: loading/writing segment info, generation control, allocation from the cache segment bitmap, and invalidation on last reference drop.
- Important symbols: `cache_seg_info_write/load()` implement double-buffered metadata selection via `PCACHE_META_INDEX_MAX`; `cache_seg_ctrl_write/load()` persist `gen/gen_seq/gen_index`; `cache_seg_init()` zeroes new on-media state and seeds empty kset data; `get_cache_segment()` allocates a free segment from `cache->seg_map`; `cache_seg_put()` invalidates the segment when `refs` reaches zero.
- Dependencies: relies on `CACHE_DEV_SEGMENT()` address arithmetic, `pcache_meta_find_latest()` / `pcache_meta_crc()` from internal metadata helpers, pmem primitives (`memcpy_flushcache`, `pmem_wmb`), and cache/backing/workqueue helpers such as `pcache_defer_reqs_kick()` and `queue_work()`.
- Integration role: this is the lifetime boundary between logical cache segment objects and durable segment state. It feeds higher cache layers with reusable segment slots and preserves traversal linkage through `next_seg`.
- Risks: control metadata writes are intentionally unlocked; correctness depends on the documented single-threaded init/final-put assumptions. `cache_seg_invalidate()` clears the allocation bit before async cleanup finishes, so correctness depends on generation tracking elsewhere to reject stale references. `get_cache_segment()` only marks a bit and returns the existing struct, so callers must ensure the returned segment is reinitialized appropriately.
- Study notes: the persistence pattern is two-slot metadata with CRC+sequence for crash recovery. The segment generation counter appears to be the primary stale-reference guard after reuse.

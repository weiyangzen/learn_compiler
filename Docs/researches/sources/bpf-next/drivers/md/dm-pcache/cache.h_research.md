# Research: sources/bpf-next/drivers/md/dm-pcache/cache.h

Source group: `group-002080-9bacbc7e24f8`
Grouped report: `Docs/researches/groups/group-002080-9bacbc7e24f8_research.md`

## `sources/bpf-next/drivers/md/dm-pcache/cache.h`
- Purpose: central pcache cache data model and inline utility header.
- Important symbols/config: cache geometry constants (`PCACHE_CACHE_SUBTREE_SIZE`, segment/kset sizes), persistent structs (`pcache_cache_info`, `pcache_cache_pos_onmedia`, `pcache_cache_kset_onmedia`), runtime structs (`pcache_cache`, `pcache_cache_segment`, `pcache_cache_key`, `pcache_cache_tree`), and many inline helpers for CRCs, tail encoding, key slicing, subtree/kset lookup, cache mode/gc percent handling.
- Dependencies/integration: almost every pcache `.c` file depends on this header. It codifies the on-media ABI for cache info, tails, keys, and control segments.
- Risks/study notes: this is the best map of the subsystem. Pay attention to generation-based invalidation (`cache_key_invalid()`), per-subtree RB trees, per-kset persistence, and the split between request-key tree and writeback/gc state.

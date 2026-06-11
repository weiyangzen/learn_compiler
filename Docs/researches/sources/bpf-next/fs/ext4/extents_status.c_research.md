# Research: sources/bpf-next/fs/ext4/extents_status.c

Source group: `group-003569-d56bade09a80`
Grouped report: `Docs/researches/groups/group-003569-d56bade09a80_research.md`

## `sources/bpf-next/fs/ext4/extents_status.c`
Purpose: implements ext4’s in-memory extent-status tree and pending-reservation tree. This cache tracks written, unwritten, delayed, and hole ranges per inode, supports fast map/fiemap/seek decisions, and maintains bigalloc delayed-reservation accounting.

Important symbols and configuration:
- Core RB-tree operations: `__es_tree_search()`, `__es_insert_extent()`, `__es_remove_extent()`, `ext4_es_lookup_extent()`.
- Public update APIs:
  - `ext4_es_insert_extent()` for authoritative status changes.
  - `ext4_es_cache_extent()` for non-destructive caching of on-disk information.
  - `ext4_es_remove_extent()` for invalidation/removal.
  - `ext4_es_insert_delayed_extent()` for delayed allocation bookkeeping.
- Search helpers: `ext4_es_find_extent_range()`, `ext4_es_scan_range()`, `ext4_es_scan_clu()`.
- Shrinker/memory pressure path: `ext4_es_register_shrinker()`, `ext4_es_unregister_shrinker()`, `__es_shrink()`, `es_reclaim_extents()`, `ext4_clear_inode_es()`.
- Bigalloc pending reservation machinery: `__insert_pending()`, `__remove_pending()`, `__revise_pending()`, `get_rsvd()`.
- Debug/validation: `ES_AGGRESSIVE_TEST`, `ext4_es_insert_extent_check()`, `KUNIT_STATIC_STUB_REDIRECT` include presence, tracepoints, proc/seq stats.

Dependencies:
- Uses `i_es_lock` for tree/pending-tree consistency.
- Coupled to delayed allocation, bigalloc cluster geometry, reservation accounting, and fast-commit replay state.
- Depends on on-disk extent lookup only in aggressive validation mode, to cross-check cache correctness.
- Maintains shrinker stats with `percpu_counter` and inode enrollment on `s_es_list`.

Integration role:
- This is the first-level mapping cache that ext4 trusts during block mapping.
- It simplifies hole vs delayed-range detection for fiemap/seek/writeback and reduces repeated traversal of the on-disk extent tree.
- It also encodes reservation side effects: when delayed extents become allocated or are removed, reservation counts and pending cluster state are revised here.

Risks and sharp edges:
- Consistency assumptions are explicitly strict: callers modifying extent mappings must synchronize with `i_data_sem`, and often with `i_rwsem`/invalidate lock/page-cache eviction.
- `ext4_es_cache_extent()` is intentionally weaker than `ext4_es_insert_extent()`; using the wrong API could silently preserve conflicting state.
- Shrinker reclaims only discretionary entries; delayed entries are “must keep.” Memory-pressure behavior therefore depends on status mix and reference bits.
- Reservation counting for bigalloc is complex and split across remove/insert/pending-tree logic; off-by-one or cluster-boundary mistakes would affect quota/space accounting.
- During fast-commit replay, many ES operations bail out early, so replay code must rebuild or tolerate missing cache state.

Study notes:
- Distinguish two trees: extent-status RB tree per inode, and pending-reservation RB tree for bigalloc.
- Read `ext4_es_insert_extent()` and `ext4_es_remove_extent()` together; they are the main correctness boundary.
- `__revise_pending()` explains when allocated extents should create/cancel pending cluster reservations.
- The large file comment at the top is operationally important: it states the locking and cache-consistency contract this file relies on.

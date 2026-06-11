# Research: sources/bpf-next/drivers/md/dm-pcache/cache_key.c

Source group: `group-002080-9bacbc7e24f8`
Grouped report: `Docs/researches/groups/group-002080-9bacbc7e24f8_research.md`

## `sources/bpf-next/drivers/md/dm-pcache/cache_key.c`
- Purpose: cache-key object management, RB-tree insertion/fixup, kset persistence, replay, cleanup of invalidated keys, and tree initialization.
- Important symbols: `cache_key_alloc/get/put`, `cache_key_insert()`, overlap-fixup helpers, `cache_kset_close()`, delayed `kset_flush_fn()`, `cache_replay()`, `cache_tree_init()/exit()`.
- Behavior/integration: keys are stored in per-subtree RB trees and also serialized into pmem ksets. Insert logic rewrites/deletes overlapping keys to keep non-overlapping logical coverage. Replay restores keys from persisted ksets and rebuilds `seg_map`/refcounts.
- Risks/study notes: this is one of the densest pcache files. The important invariant is that logical key ranges in a subtree stay normalized after inserts, including placeholder “empty” keys for read misses. Replay and cleanup both depend on generation-based invalidation.

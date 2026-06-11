# Research: sources/bpf-next/drivers/md/dm-pcache/cache_gc.c

Source group: `group-002080-9bacbc7e24f8`
Grouped report: `Docs/researches/groups/group-002080-9bacbc7e24f8_research.md`

## `sources/bpf-next/drivers/md/dm-pcache/cache_gc.c`
- Purpose: garbage-collection worker that advances the persisted key tail and releases cache-segment references once old keysets are safely behind the dirty tail.
- Important symbols: `need_gc()`, `last_kset_gc()`, `pcache_cache_gc_fn()`, and `cache_key_gc()` (currently just `cache_seg_put()`).
- Behavior/integration: GC reads on-media ksets from the current key tail, validates `magic` and CRC, checks used-segment percentage against configurable threshold, then either advances within a segment or follows a `PCACHE_KSET_FLAGS_LAST` link to the next segment and clears the old segment bit.
- Risks/study notes: GC correctness depends on the relationship between `dirty_tail` and `key_tail`; it intentionally stops if corruption is detected and permanently increments `gc_errors` to prevent retrying partial GC. This is conservative but means metadata corruption can halt reclamation.

# Research: sources/bpf-next/drivers/base/regmap/regcache-rbtree.c

Source group: `group-001056-068960ad4726`
Grouped report: `Docs/researches/groups/group-001056-068960ad4726_research.md`

## `sources/bpf-next/drivers/base/regmap/regcache-rbtree.c`
- Purpose: rbtree-based sparse cache storing variable-length contiguous blocks plus per-register presence bitmaps.
- Important symbols: node/context types `regcache_rbtree_node`, `regcache_rbtree_ctx`; lookup/insert helpers; debugfs dumper `rbtree_show()` under `CONFIG_DEBUG_FS`; lifecycle `regcache_rbtree_init()/exit()/populate()`; point ops `regcache_rbtree_read()/write()`; block growth `regcache_rbtree_insert_to_block()`; sync/drop routines; backend descriptor `regcache_rbtree_ops`.
- Dependencies: kernel rbtree, bitmap helpers, regmap cache block sync helper, optional debugfs.
- Integration role: classic sparse cache backend that clusters nearby registers into blocks to reduce metadata cost while keeping sparse coverage.
- Risks: block-extension heuristics use distance thresholds and can realloc/memmove both value storage and presence bitmap; correctness depends on avoiding overlapping blocks; sync delegates to `regcache_sync_block()` and uses async completion semantics.
- Study notes: `cached_rbnode` is a hot-path locality optimization; initial block size may be inferred from readable ranges in `rd_table`.

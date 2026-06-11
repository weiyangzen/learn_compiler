# Research: sources/bpf-next/drivers/base/regmap/regcache-maple.c

Source group: `group-001056-068960ad4726`
Grouped report: `Docs/researches/groups/group-001056-068960ad4726_research.md`

## `sources/bpf-next/drivers/base/regmap/regcache-maple.c`
- Purpose: maple-tree-backed sparse cache optimized around contiguous register blocks with efficient range operations and raw sync support.
- Important symbols: point ops `regcache_maple_read()/write()/drop()`; sync path `regcache_maple_sync()` with helper `regcache_maple_sync_block()`; lifecycle `regcache_maple_init()/exit()/populate()`; block builder `regcache_maple_insert_block()`; backend descriptor `regcache_maple_ops`.
- Dependencies: maple tree API, RCU read-side walking, regmap raw-write capability, external locking relationship between regmap lock and maple tree internal lock.
- Integration role: sparse cache alternative to rbtree, using maple tree ranges containing heap arrays of contiguous register values; especially suited to defaults grouped into runs.
- Risks: write path merges adjacent lower/upper blocks by allocating new arrays and freeing old ones, so failure handling matters; sync temporarily drops RCU/read traversal to perform writes; populate assumes `reg_defaults` are ordered and contiguous runs are meaningful.
- Study notes: maple nodes store arrays keyed by exact register range, not per-entry objects; comments explicitly note maple locking is redundant but still required for lockdep.

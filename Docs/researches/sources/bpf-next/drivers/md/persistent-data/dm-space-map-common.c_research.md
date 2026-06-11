# Research: sources/bpf-next/drivers/md/persistent-data/dm-space-map-common.c

Source group: `group-002094-56294a2dd057`
Grouped report: `Docs/researches/groups/group-002094-56294a2dd057_research.md`

## `sources/bpf-next/drivers/md/persistent-data/dm-space-map-common.c`
- Purpose: shared low-level space-map engine managing per-block reference counts using bitmap blocks plus an overflow btree for counts greater than 2.
- Important symbols/configuration: index/bitmap validators, `struct ll_disk` initialization/open/create paths, bitmap encoding helpers (`sm_lookup_bitmap`, `sm_set_bitmap`), free-block search, `sm_ll_insert/inc/dec/commit`, and metadata-vs-disk index backends.
- Dependencies: transaction manager for block shadowing/allocation, btree for bitmap index and overflow refcounts, checksum validators, and `dm_hash_block()` for cache indexing.
- Integration role: this is the real allocator/accounting core beneath both metadata and regular disk space-map frontends.
- Risks: encoding is dense and subtle: 2 bits per block encode `0`, `1`, `2`, or “many”, with exact counts >2 stored separately. Increment/decrement paths temporarily drop bitmap locks when touching overflow leaves, so context management (`inc_context`) is critical. Metadata variant is size-limited by a fixed inline index; disk variant uses a btree-backed cacheable index.
- Study notes: `none_free_before` is a search hint to accelerate free-space scans inside bitmap blocks. `sm_ll_find_common_free_block()` is rollback-safe allocation logic: a block must be free in both old and current transactions.

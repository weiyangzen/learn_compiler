# Research: sources/bpf-next/drivers/md/dm-vdo/indexer/sparse-cache.h

Source group: `group-002087-5c6436b24533`
Grouped report: `Docs/researches/groups/group-002087-5c6436b24533_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/indexer/sparse-cache.h`
- Purpose: declares sparse-cache creation, membership check, coordinated update, invalidation, and search APIs.
- Important symbols: opaque `struct sparse_cache`, forward-declared `struct index_zone`, and the read/update/search functions.
- Integration/risk: header comments document the core concurrency contract better than the type system does; callers must invoke `uds_update_sparse_cache()` from all zones with the same chapter.

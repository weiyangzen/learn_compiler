# Research: sources/bpf-next/drivers/md/dm-pcache/cache_req.c

Source group: `group-002080-9bacbc7e24f8`
Grouped report: `Docs/researches/groups/group-002080-9bacbc7e24f8_research.md`

## `sources/bpf-next/drivers/md/dm-pcache/cache_req.c`
- Purpose: request-path logic for pcache reads, writes, cache misses, cache-data allocation, and flush handling.
- Important symbols: `cache_data_alloc()`, `cache_copy_from_req_bio()`, `cache_copy_to_req_bio()`, miss-read completion `miss_read_end_req()`, read-walk callbacks (`read_before`, `read_overlap_*`, `read_walk_finally`), `cache_read()`, `cache_write()`, and `pcache_cache_handle_req()`.
- Behavior/integration: reads walk the RB-tree and satisfy hits directly from cached segments while turning misses into backing-device reads, optionally inserting placeholder keys; writes allocate cache space, copy bio data into cache segments, normalize overlaps, and append persistent key metadata; flush requests close all ksets.
- Risks/study notes: the most subtle behavior is placeholder empty keys for miss reads, which avoid duplicate concurrent fills but require careful overwrite/delete handling. Another key detail is per-CPU data-head allocation for cache write placement and the “re-search” loop when invalid/overlapping keys mutate the tree during traversal.

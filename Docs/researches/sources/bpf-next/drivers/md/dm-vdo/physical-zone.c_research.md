# Research: sources/bpf-next/drivers/md/dm-vdo/physical-zone.c

Source group: `group-002088-dea1fb549f9f`
Grouped report: `Docs/researches/groups/group-002088-dea1fb549f9f_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/physical-zone.c`
- Purpose: manages physical zones, per-PBN in-flight lock maps, fixed-size PBN lock pools, and cross-zone block allocation/retry behavior.
- Important symbols/config:
  - Lock typing: `enum pbn_lock_type` implementation table `LOCK_IMPLEMENTATIONS`.
  - Lock APIs: `vdo_is_pbn_read_lock`, `vdo_downgrade_pbn_write_lock`, `vdo_claim_pbn_lock_increment`, provisional-reference helpers.
  - Pool internals: `idle_pbn_lock`, `pbn_lock_pool`, `make_pbn_lock_pool`, `borrow_pbn_lock_from_pool`, `return_pbn_lock_to_pool`.
  - Zone init/lifecycle: `initialize_zone`, `vdo_make_physical_zones`, `vdo_free_physical_zones`.
  - Lock map operations: `vdo_get_physical_zone_pbn_lock`, `vdo_attempt_physical_zone_pbn_lock`, `vdo_release_physical_zone_pbn_lock`.
  - Allocation path: `allocate_and_lock_block`, `continue_allocating`, `retry_allocation`, `vdo_allocate_block_in_zone`.
- Dependencies/integration:
  - Uses `int_map` keyed by PBN, block allocator/scrub waiters, data-vio completion flow, and slab depot allocators.
- Risks:
  - Lock pool is fixed-size (`LOCK_POOL_CAPACITY`); exhaustion is treated as an error path that “should never happen”.
  - `increments_claimed` can exceed `increment_limit` by design; callers must honor boolean claim result.
  - Cross-zone allocation retry mutates callback thread ID and resubmits completion, so thread-affinity assumptions matter.
- Study notes:
  - New allocations immediately acquire a write lock and a provisional reference; that reference is released if the lock ultimately disappears without becoming a real mapping.
  - Lock release removes the map entry only when `holder_count` drops to zero.

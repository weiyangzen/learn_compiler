# Research: sources/bpf-next/fs/xfs/xfs_mru_cache.c

Source group: `group-003705-b242d62215aa`
Grouped report: `Docs/researches/groups/group-003705-b242d62215aa_research.md`

## `sources/bpf-next/fs/xfs/xfs_mru_cache.c`
Purpose: generic MRU cache with time-bucketed expiration and delayed-work reaping.

Important symbols/configuration:
- `struct xfs_mru_cache` combines radix-tree lookup, an array of list buckets, a reap list, timing metadata, and a delayed-work reaper.
- `_xfs_mru_cache_migrate` advances time buckets and moves expired groups to the reap list.
- `_xfs_mru_cache_list_insert` places touched/inserted elements into the current MRU bucket and schedules reaping.
- `_xfs_mru_cache_clear_reap_list` deletes expired entries from the radix tree and invokes the client free callback outside the spinlock.
- Public lifecycle/API: `xfs_mru_cache_init/uninit/create/destroy/insert/remove/delete/lookup/done`.

Dependencies/integration:
- Uses radix trees, doubly linked lists, delayed work, and a dedicated global workqueue `xfs_mru_reap_wq`.
- Clients supply `xfs_mru_cache_elem` embedding and a free callback.

Risks:
- `lookup` returns with the internal spinlock still held; callers must pair with `xfs_mru_cache_done` and must not sleep first.
- Timing is bucket-granular; entries can live longer than nominal lifetime by up to one bucket interval.
- Reap scheduling and lock dropping in `_clear_reap_list` are subtle but necessary to avoid freeing under spinlock.

Study notes:
- The design trades exact per-entry deadlines for O(1) list maintenance and grouped expiration.
- Bucket migration, not per-entry timestamps, is the central concept.

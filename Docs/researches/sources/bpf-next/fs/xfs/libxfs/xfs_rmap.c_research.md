# Research: sources/bpf-next/fs/xfs/libxfs/xfs_rmap.c

Source group: `group-003691-9f96934ee285`
Grouped report: `Docs/researches/groups/group-003691-9f96934ee285_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_rmap.c`
- Purpose: implements reverse-mapping record lookup, validation, map/unmap/convert operations, deferred rmap intent finishing, overlapping reflink-aware variants, owner-count queries, and optional live update hooks.
- Important symbols: `xfs_rmap_lookup_{le,eq}`, `xfs_rmap_get_rec`, `xfs_rmap_insert`, `xfs_rmap_{map,unmap,convert}`, shared variants `*_shared`, `xfs_rmap_finish_one`, `__xfs_rmap_finish_intent`, `xfs_rmap_count_owners`, `xfs_rmap_has_other_keys`, intent-add helpers.
- Core logic: non-reflink or metadata rmaps can often update in place because only one owner exists per physical range; reflink data rmaps can overlap, so key-changing operations use delete+insert and specialized neighbor searches (`xfs_rmap_find_left_neighbor`, `xfs_rmap_lookup_le_range`) to avoid confusing adjacent owners.
- Dependencies: generic btree/rmap btree ops, allocator/freelist setup for deferred completion, inode/fork owner info, rtgroup support, hook framework under `CONFIG_XFS_LIVE_HOOKS`, trace/error/health code.
- Integration role: this is the ownership index for both data and metadata. Refcount CoW helpers call non-file owner updates with `XFS_RMAP_OWN_COW`; file mapping code queues rmap intents through `xfs_rmap_{map,unmap,convert}_extent`.
- Risks: reflink overlap makes cursor assumptions unsafe, hence the many shared-specific slow paths; special owners `XFS_RMAP_OWN_NULL` and `XFS_RMAP_OWN_UNKNOWN` loosen checks for growfs and EFI recovery and are easy to misuse; owner/offset/flag validation is strict and corruption-triggering.
- Study notes: start with `xfs_rmap_check_irec` and `xfs_rtrmap_check_irec` for record rules, then compare `xfs_rmap_map` vs `xfs_rmap_map_shared`, and `xfs_rmap_convert` vs `xfs_rmap_convert_shared`; the state-bit machine in convert paths is the densest logic in this subset.

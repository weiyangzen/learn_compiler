# Research: sources/bpf-next/fs/ocfs2/move_extents.c

Source group: `group-003644-cbb8b138dfb2`
Grouped report: `Docs/researches/groups/group-003644-cbb8b138dfb2_research.md`

## `sources/bpf-next/fs/ocfs2/move_extents.c`
- Purpose: online extent relocation/defragmentation engine behind `OCFS2_IOC_MOVE_EXT`, with support for best-effort goal moves and threshold-based auto-defrag.
- Important symbols/config: `struct ocfs2_move_extents_context` carries inode, range, extent tree, allocator contexts, refcount location, and deferred deallocs; core movers are `__ocfs2_move_extent()`, `ocfs2_defrag_extent()`, `ocfs2_move_extent()`, and `__ocfs2_move_extents_range()`; goal validation/probing is done by `ocfs2_validate_and_adjust_move_goal()`, `ocfs2_find_victim_alloc_group()`, and `ocfs2_probe_alloc_group()`.
- Dependencies/integration: touches nearly every metadata subsystem relevant to extents: inode/rw locks, journaling, truncate log, local/global allocators, refcount trees for reflinked extents, extent cache invalidation, and writeback sync after COW-style duplication.
- Risks/study notes: operations are deliberately partial in some modes and return moved length/new offset even on failure; goal validation is only best-effort because bitmap state can change later; refcounted extents add extra lock/credit complexity; after extent replacement the code explicitly truncates extent-map cache to avoid stale flags.

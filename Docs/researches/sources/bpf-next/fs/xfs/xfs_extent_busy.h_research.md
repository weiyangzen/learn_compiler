# Research: sources/bpf-next/fs/xfs/xfs_extent_busy.h

Source group: `group-003701-d62eed701664`
Grouped report: `Docs/researches/groups/group-003701-d62eed701664_research.md`

## `sources/bpf-next/fs/xfs/xfs_extent_busy.h`
- Declares the busy-extent data structures, flag bits, public APIs, sorting helper, and the `xfs_group_has_extent_busy` policy macro.
- Important symbols are `struct xfs_extent_busy`, `struct xfs_busy_extents`, `XFS_EXTENT_BUSY_DISCARDED`, and `XFS_EXTENT_BUSY_SKIP_DISCARD`.
- Integration role is allocator/log/discard coordination across AGs and RT groups. Study note: zoned RT groups opt out of busy tracking because zone reset semantics already serialize block reuse.

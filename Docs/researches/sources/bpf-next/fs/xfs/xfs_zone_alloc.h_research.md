# Research: sources/bpf-next/fs/xfs/xfs_zone_alloc.h

Source group: `group-003709-5b9a51bf9b2c`
Grouped report: `Docs/researches/groups/group-003709-5b9a51bf9b2c_research.md`

## `sources/bpf-next/fs/xfs/xfs_zone_alloc.h`
- Purpose: exported zoned-allocation API for other XFS components.
- Important symbols: `struct xfs_zone_alloc_ctx`, reservation flags `XFS_ZR_GREEDY`, `XFS_ZR_NOWAIT`, `XFS_ZR_RESERVED`, prototypes for reservation, submission, free, end-io, stats, and mount/GC lifecycle.
- Dependencies/config: `CONFIG_XFS_RT` gates real implementations of mount/GC helpers; otherwise stubs return `-EIO` or no-op.
- Integration role: separates generic callers from the zoned allocator implementation details and provides a stable call surface.
- Risks: caller must pair reserve/unreserve and manage `open_zone` ownership through the context correctly.
- Study notes: this header is the best short inventory of zoned-RT entrypoints.

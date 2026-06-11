# Research: sources/bpf-next/fs/xfs/xfs_bmap_util.h

Source group: `group-003699-f119a1190e01`
Grouped report: `Docs/researches/groups/group-003699-f119a1190e01_research.md`

## `sources/bpf-next/fs/xfs/xfs_bmap_util.h`
- Purpose: declarations for bmap utility helpers and related types.
- Important symbols: `xfs_bmap_punch_delalloc_range`, `struct kgetbmap`, `xfs_getbmap`, file-space manipulation APIs, EOF block helpers, `xfs_swap_extents`, `xfs_flush_unmap_range`, realtime allocation stub `xfs_bmap_rtalloc`.
- Dependencies: `CONFIG_XFS_RT` controls the realtime allocator stub behavior.
- Integration role: public internal header for extent-manipulation services used across XFS.
- Risks: when realtime support is off, attempted RT allocation is treated as corruption via `-EFSCORRUPTED`.
- Study notes: the header cleanly separates generic API from internals still provided by `xfs_bmap.c`.

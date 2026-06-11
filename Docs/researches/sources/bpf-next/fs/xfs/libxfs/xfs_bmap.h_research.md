# Research: sources/bpf-next/fs/xfs/libxfs/xfs_bmap.h

Source group: `group-003685-29732c5ee44e`
Grouped report: `Docs/researches/groups/group-003685-29732c5ee44e_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_bmap.h`
Public interface and shared definitions for block mapping. It exposes the per-allocation working set, bmapi flag vocabulary, special sentinel startblock values, fork/state helpers, and prototypes for mapping, unmapping, extent conversion, collapse/insert/split, deferred intents, and validation.

Important symbols/configuration:
- `struct xfs_bmalloca`: central mutable context for allocation/write paths. Carries transaction/inode, neighboring extents, requested offset/length, chosen block, cursor state, allocation mode flags, and behavioral booleans such as `eof`, `wasdel`, `aeof`, `conv`.
- `XFS_BMAPI_*` flags define the API contract: `ENTIRE`, `METADATA`, `ATTRFORK`, `PREALLOC`, `CONTIG`, `CONVERT`, `ZERO`, `REMAP`, `COWFORK`, `NODISCARD`, `NORMAP`, `EXTSZALIGN`.
- Sentinel mappings: `DELAYSTARTBLOCK` and `HOLESTARTBLOCK`.
- Merge/surgery state bits: `BMAP_LEFT_*`, `BMAP_RIGHT_*`, `BMAP_ATTRFORK`, `BMAP_COWFORK`.
- Deferred intent type and payload: `enum xfs_bmap_intent_type`, `struct xfs_bmap_intent`.

Dependencies and integration:
- This header ties together inode forks, transactions, btree cursors, iomap consumers, and deferred-op infrastructure.
- Inline helpers (`xfs_bmapi_whichfork`, `xfs_bmap_is_real_extent`, `xfs_bmap_fork_to_state`) normalize fork selection and extent classification for callers throughout XFS.

Risks and study notes:
- Flag combinations are semantically constrained; comments document forbidden mixes such as `PREALLOC|ZERO` and attr-fork restrictions for remap.
- `struct xfs_bmalloca` fields are tightly coupled to `xfs_bmap.c` control flow; misuse outside those paths would be easy.
- Good entry points for understanding the subsystem API surface are `xfs_bmapi_read`, `xfs_bmapi_write`, `xfs_bunmapi`, and `xfs_bmapi_convert_delalloc`.

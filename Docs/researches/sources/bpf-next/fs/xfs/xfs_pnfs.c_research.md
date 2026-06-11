# Research: sources/bpf-next/fs/xfs/xfs_pnfs.c

Source group: `group-003705-b242d62215aa`
Grouped report: `Docs/researches/groups/group-003705-b242d62215aa_research.md`

## `sources/bpf-next/fs/xfs/xfs_pnfs.c`
Purpose: pNFS block-layout support for XFS, including layout breakage, block mapping, and commit back into filesystem metadata.

Important symbols/configuration:
- `xfs_break_leased_layouts` coordinates with VFS `break_layout`, potentially dropping/reacquiring XFS IO locks.
- `xfs_fs_get_uuid` exposes filesystem UUID plus on-disk offset for client device identity.
- `xfs_fs_map_blocks` hands block layouts to pNFS clients, flushing/invalidation local pagecache, allocating blocks for writes if necessary, and forcing log persistence.
- `xfs_fs_map_update_inode` updates timestamps/SUID/SGID/prealloc state in a synchronous transaction.
- `xfs_fs_commit_blocks` converts unwritten extents, validates size extension, updates inode timestamps/size, and commits synchronously.
- `xfs_pnfs_validate_isize` ensures size growth lands in fully allocated written blocks.

Dependencies/integration:
- Depends on iomap, bmap, log forcing, VFS layout breaking, pagecache invalidation, and inode transaction machinery.
- Wired in only when block-layout export support is enabled.

Risks:
- Locking is subtle: IOLOCK and inode locks interact with VFS layout callbacks and direct allocation paths.
- Realtime and reflink inodes are rejected because exported semantics/dev identification are insufficient here.
- Server crash safety depends on forcing transactions/log after block allocation.

Study notes:
- There are two phases for writes: map/allocate-and-persist blocks, then later commit written extents and size/timestamps.
- This code is about coherence with remote clients as much as extent mapping.

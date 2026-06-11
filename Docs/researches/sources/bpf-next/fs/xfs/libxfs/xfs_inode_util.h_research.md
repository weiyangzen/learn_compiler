# Research: sources/bpf-next/fs/xfs/libxfs/xfs_inode_util.h

Source group: `group-003690-003b4963e383`
Grouped report: `Docs/researches/groups/group-003690-003b4963e383_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_inode_util.h`
Purpose: declarations for inode utility functions and file-creation context.

Important symbols/configuration:
- `struct xfs_icreate_args`: creation inputs (`idmap`, `pip`, `rdev`, `mode`, `flags`).
- Creation flags: `XFS_ICREATE_TMPFILE`, `XFS_ICREATE_INIT_XATTRS`, `XFS_ICREATE_UNLINKABLE`.
- Timestamp-change flags for `xfs_trans_ichgtime`: `XFS_ICHGTIME_*`.
- Prototypes for flag translation, inode init/uninit, unlinked-list operations, and link count helpers.

Dependencies:
- Shared by inode allocation, directory, and transaction code.

Integration role:
- Small contract surface for inode lifecycle operations.
- Documents creation-time semantics around idmapping and detached/tree-root files.

Risks:
- Header comment notes partial reliance on VFS uid/gid propagation; callers must supply correct `idmap`.

Study notes:
- `xfs_icreate_args` is the key structure to follow into `xfs_inode_init`.

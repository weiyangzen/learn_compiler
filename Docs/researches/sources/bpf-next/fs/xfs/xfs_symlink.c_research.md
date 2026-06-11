# Research: sources/bpf-next/fs/xfs/xfs_symlink.c

Source group: `group-003707-8ba63c9571e9`
Grouped report: `Docs/researches/groups/group-003707-8ba63c9571e9_research.md`

## `sources/bpf-next/fs/xfs/xfs_symlink.c`
- Purpose: implements symlink read, create, and inactive-time cleanup for XFS, including both inline and remote symlink storage.
- Important symbols:
  - `xfs_readlink()` validates inode state and symlink length, then reads either local fork data or remote blocks via `xfs_symlink_remote_read()`.
  - `xfs_symlink()` performs quota allocation, optional parent-pointer setup, transaction allocation, inode creation, target write, and directory entry insertion.
  - `xfs_inactive_symlink()` / `xfs_inactive_symlink_rmt()` reclaim remote symlink blocks during inode inactivation.
- Dependencies: heavy use of XFS transaction, inode, quota, directory, parent-pointer, remote-symlink, and health APIs; interacts with VFS via `i_size_write` and inode mode updates.
- Integration role: this is the symlink implementation behind VFS operations, and it participates in journaling, quota charging, parent-pointer updates, and corruption reporting.
- Risks:
  - Cleanup is transaction-sensitive: comments explicitly avoid recursive transactions and deadlocks during error unwinding.
  - Remote symlink reclaim rewrites inode type to regular file after zeroing size; that is intentional corruption-avoidance behavior and surprising if read out of context.
  - `dp` lock release is partly delegated to transaction cancel paths, so future edits must preserve lock ownership assumptions.
- Study notes:
  - Inline-vs-remote split is determined by `pathlen <= XFS_LITINO(mp)` and parent-pointer feature state.
  - Corruption handling marks the inode sick with `XFS_SICK_INO_SYMLINK` and returns `-EFSCORRUPTED`; that pattern is worth comparing with other XFS object verifiers.

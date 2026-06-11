# Research: sources/bpf-next/fs/xfs/libxfs/xfs_metadir.c

Source group: `group-003690-003b4963e383`
Grouped report: `Docs/researches/groups/group-003690-003b4963e383_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_metadir.c`
Purpose: metadata-directory-tree helpers for locating, creating, linking, committing, and cancelling updates to metadata inodes.

Important symbols/configuration:
- `xfs_metadir_update`: update context passed across start/create/link/commit/cancel.
- `xfs_metadir_lookup`, `xfs_metadir_load`: name lookup and typed inode load within metadir hierarchy.
- `xfs_metadir_start_create`, `xfs_metadir_create`: transaction allocation, locking, inode allocation, and directory insertion for metadata files.
- `xfs_metadir_start_link`, `xfs_metadir_link` are userspace-only (`#ifndef __KERNEL__`) hardlink helpers.
- `xfs_metadir_commit`, `xfs_metadir_cancel`, `xfs_metadir_teardown`: lifecycle cleanup.
- `xfs_metadir_mkdir`: convenience wrapper for creating a metadata subdirectory.

Dependencies:
- Relies on parent-pointer update machinery, dir/da code, inode allocation/creation, transaction reservation helpers, metadir feature checks, and metafile flagging.

Integration role:
- Abstraction layer for metadata inodes that must live inside the protected metadata directory tree instead of the normal namespace.
- Ensures created metadata inodes get metadata flags and never become ordinary user-visible files.

Risks:
- Caller-visible contract allows returning a live inode even when function returns error; caller must finish setup before release.
- Directory parent must already exist; no path traversal/creation beyond final component is implemented here.
- Locking and transaction-join sequencing are subtle because `xfs_dialloc` can roll the transaction.

Study notes:
- This is intentionally not a general pathname layer; it only manages one component under an already-open metadata directory inode.
- Parent-pointer context is preallocated before transaction work begins.

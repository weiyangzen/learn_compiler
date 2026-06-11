# Research: sources/bpf-next/fs/xfs/libxfs/xfs_dir2.c

Source group: `group-003687-c6ab11d21f54`
Grouped report: `Docs/researches/groups/group-003687-c6ab11d21f54_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_dir2.c`
- Purpose: top-level directory operations layer for v2/v3 directories: mount-time geometry setup, format dispatch, generic lookup/create/remove/replace, hash/compare policy, and high-level child/rename/exchange helpers.
- Important symbols: `xfs_da_mount` / `xfs_da_unmount`, `xfs_dir2_format`, `xfs_dir_{create,lookup,remove,replace}_args`, `xfs_dir_{create,add,remove,exchange,rename}_child*`, `xfs_dir2_hashname`, `xfs_dir2_compname`, `xfs_mode_to_ftype`, and the special names `xfs_name_dot` / `xfs_name_dotdot`.
- Dependencies: relies on `xfs_da_btree` geometry and hash helpers, format-specific dir backends (`sf`, `block`, `leaf`, `node`), inode/link-count helpers, parent-pointer xattr helpers, AG/ialloc helpers, and optional live hooks under `CONFIG_XFS_LIVE_HOOKS`.
- Integration role: this is the directory-facing API layer that converts VFS-like operations into whichever on-disk directory format currently applies, while also coordinating inode timestamps, link counts, parent pointers, and rename semantics.
- Risks: rename/exchange paths combine dirent edits, `..` rewrites, link count updates, whiteout handling, and parent-pointer maintenance, so ordering is critical. `xfs_dir2_format` infers storage format from inode fork format plus extent layout; corruption in those metadata can misroute operations. Case-insensitive mode changes both hashing and compare semantics.
- Study notes: understand `xfs_da_mount` first because it computes all geometry used elsewhere. Then read `xfs_dir2_format`, followed by the generic CRUD wrappers, then the child/rename helpers, which are the highest-level directory mutation flows shown here.

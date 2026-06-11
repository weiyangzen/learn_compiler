# Research: sources/bpf-next/fs/xfs/libxfs/xfs_parent.c

Source group: `group-003690-003b4963e383`
Grouped report: `Docs/researches/groups/group-003690-003b4963e383_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_parent.c`
Purpose: implements parent-pointer extended attribute semantics for directory reachability tracking and repair.

Important symbols/configuration:
- Validators: `xfs_parent_namecheck`, `xfs_parent_valuecheck`.
- Hashing: `xfs_parent_hashval`, `xfs_parent_hashattr`; mixes dirent hash with parent inode number to distinguish hardlinks.
- `xfs_parent_da_args_init`: canonical setup of attr args for parent-pointer operations.
- Update operations: `xfs_parent_addname`, `xfs_parent_removename`, `xfs_parent_replacename`.
- Parse/repair helpers: `xfs_parent_from_attr`, `xfs_parent_lookup`, `xfs_parent_set`, `xfs_parent_unset`.
- `xfs_parent_iread_extents`: ensures attr fork exists and extents are loaded before mutations.

Dependencies:
- Built atop xattr/attr-da code, dir name hashing/validation, inode attr fork loading, deferred attr logging, and feature bit `xfs_has_parent`.

Integration role:
- Keeps child inodes annotated with parent references as logged xattrs.
- Used by directory/metadir update code and likely repair/scrub workflows.

Risks:
- Parent pointers are always logged ops and must remain local-format values; remote/incomplete attr states are rejected.
- Operations assume attr fork existence is mandatory when parent pointers are enabled; missing attr fork is treated as corruption.
- Repair helpers bypass transactions/ilocks intentionally and are only for specialized repair flows.

Study notes:
- The attribute namespace is effectively “filename -> parent record” with collision-resistant hashing per parent.
- Good file for understanding how the parent-pointers feature piggybacks on generic xattr infrastructure.

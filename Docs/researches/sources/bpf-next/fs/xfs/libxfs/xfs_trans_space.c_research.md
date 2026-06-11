# Research: sources/bpf-next/fs/xfs/libxfs/xfs_trans_space.c

Source group: `group-003692-0008491b4436`
Grouped report: `Docs/researches/groups/group-003692-0008491b4436_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_trans_space.c`
Purpose: computes disk-space reservation counts in filesystem blocks for namespace operations and parent-pointer side effects.

Important symbols/configuration:
- `xfs_parent_calc_space_res` models parent-pointer attribute space as attr-tree insertion plus data-fork extent-add space.
- `xfs_create_space_res`, `xfs_mkdir_space_res`, `xfs_link_space_res`, `xfs_symlink_space_res`, `xfs_remove_space_res`, `xfs_rename_space_res` build higher-level block reservations.
- Parent-pointer feature checks (`xfs_has_parent`) add extra space requirements for create/link/remove/rename paths.

Dependencies/integration:
- Uses macros from `xfs_trans_space.h` and geometry already cached in the mount.
- Complements `xfs_trans_resv.c`: this file is about block reservations, not log-space reservations.

Risks:
- Rename accounting depends on `target_exists` and `has_whiteout`; callers must choose the right flags to avoid under-reserving space.
- Parent-pointer space is treated structurally, not from actual xattr size serialization beyond name length contribution.

Study notes:
- This file is the block-space analogue to log reservation logic.
- Symlink space reservation includes target blocks directly, unlike most namespace ops.

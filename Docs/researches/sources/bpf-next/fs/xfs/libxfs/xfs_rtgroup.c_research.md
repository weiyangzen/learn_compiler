# Research: sources/bpf-next/fs/xfs/libxfs/xfs_rtgroup.c

Source group: `group-003692-0008491b4436`
Grouped report: `Docs/researches/groups/group-003692-0008491b4436_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_rtgroup.c`
Purpose: implements in-core realtime group lifecycle, metadata-inode management, RT superblock verification/logging, and lock/join helpers for RT-group operations.

Important symbols/configuration:
- `xfs_rtgroup_min_block`, `__xfs_rtgroup_extents`, `xfs_rtgroup_calc_geometry` derive per-group extent/block geometry, with special handling for group 0 when an RT superblock exists.
- `xfs_rtgroup_alloc` / `xfs_initialize_rtgroups` allocate and register `struct xfs_rtgroup` objects via generic group infrastructure (`xfs_group_insert` / `xfs_group_free`).
- `xfs_rtgroup_lock`, `xfs_rtgroup_unlock`, `xfs_rtgroup_trans_join` coordinate metadata inode locking for bitmap/summary/rmap/refcount, with zoned filesystems skipping bitmap/summary locking.
- `xfs_rtginode_ops[]` is the central table mapping RT metadata inode kinds to metafile type, health flag, allowed inode formats, feature predicate, and create callback.
- `xfs_rtsb_*` verifiers and `xfs_rtsb_buf_ops` define the RT superblock on-disk validation path; `xfs_update_rtsb` / `xfs_log_rtsb` mirror primary SB fields into the RT SB buffer.

Dependencies/integration:
- Heavily depends on mount/superblock feature predicates (`xfs_has_rtgroups`, `xfs_has_rtsb`, `xfs_has_zoned`, `xfs_has_rmapbt`, `xfs_has_reflink`).
- Integrates with metadir support (`xfs_metadir_*`) to load/create per-RTG metadata files when RT groups are enabled; falls back to legacy `sb_rbmino` / `sb_rsumino` on non-RTG filesystems.
- Hooks health tracking through `xfs_group_mark_sick`, `xfs_fs_mark_sick`, and corruption macros.
- Transaction integration is explicit: metadata inodes must be locked first, then joined with `xfs_trans_ijoin`.

Risks:
- Geometry update paths depend on correct `sb_rgcount`, `sb_rgextents`, `sb_rextents`, and `sb_rextsize`; stale values will mis-size the tail RT group.
- `xfs_rtginode_load` validates inode format and `i_projid == rgno`; any mismatch hard-fails as corruption.
- Zoned/non-zoned split changes locking behavior materially; callers must request the right lock flags.

Study notes:
- This file is the control plane for RT groups: geometry, inode discovery/creation, and RTSB verification live here, while actual btree behavior is delegated to RT rmap/refcount files and bitmap code.
- The `i_projid` field is repurposed as the RT group number for RT metadata inodes.

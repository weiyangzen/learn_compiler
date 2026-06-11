# Research: sources/bpf-next/fs/xfs/libxfs/xfs_sb.c

Source group: `group-003692-0008491b4436`
Grouped report: `Docs/researches/groups/group-003692-0008491b4436_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_sb.c`
Purpose: centralizes superblock validation, disk/in-core conversion, mount geometry derivation, SB logging/sync, and filesystem geometry export, including RT-group/zoned feature support.

Important symbols/configuration:
- Version/feature validation is split across `xfs_sb_validate_v5_features`, `xfs_sb_good_version`, `xfs_validate_sb_read`, `xfs_validate_sb_write`, and `xfs_validate_sb_common`.
- Realtime geometry validation uses `xfs_validate_rt_geometry`, `xfs_validate_sb_rtgroups`, `xfs_validate_sb_zoned`, `xfs_compute_rgblklog`, and `xfs_compute_rextslog`.
- Disk/in-core marshaling is done by `__xfs_sb_from_disk`, `xfs_sb_from_disk`, `xfs_sb_to_disk`, with quota-field compatibility transforms in `xfs_sb_quota_from_disk` / `_to_disk`.
- `xfs_sb_mount_rextsize` and `xfs_sb_mount_common` populate cached mount geometry, including RT group layout and all btree max/min records.
- `xfs_log_sb`, `xfs_sync_sb`, `xfs_sync_sb_buf`, and `xfs_update_secondary_sbs` are the writeback/logging control points.
- `xfs_fs_geometry` exports a feature-annotated geometry struct to callers.

Dependencies/integration:
- Pulls in nearly every major feature subsystem: AGs, rtbitmap, rtrmap, rtrefcount, reflink, zoned, metadir, exchange-range, parent pointers.
- RT-group support is wired into SB semantics via `XFS_SB_FEAT_INCOMPAT_METADIR`; zoned support adds `rtstart`, `rtreserved`, and optionally daddr gaps.
- Mount-time geometry caches (`m_groups`, `m_*_mxr/mnr`) are prerequisites for many other files in this subset.

Risks:
- Validation is strict for many cross-field invariants; feature bits and geometry must agree exactly or mount/write verify fails.
- RT-group enablement requires exchange-range support and consistent `sb_rgblklog`; mismatches are treated as corruption/invalid configuration.
- `xfs_sb_to_disk` mutates `from->sb_bad_features2` to mirror `sb_features2`, so callers must tolerate this side effect.

Study notes:
- This file is where RT groups become mount geometry: `sb_rgextents`, `sb_rgcount`, `sb_rgblklog`, `sb_rtstart`, and zone-gap support are translated into `mp->m_groups[XG_TYPE_RTG]`.
- `xfs_log_sb` also updates `sb_frextents` only for RT groups on non-zoned filesystems, showing the zoned free-space model differs materially.

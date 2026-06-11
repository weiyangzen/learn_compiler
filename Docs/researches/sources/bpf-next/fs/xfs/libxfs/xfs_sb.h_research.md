# Research: sources/bpf-next/fs/xfs/libxfs/xfs_sb.h

Source group: `group-003692-0008491b4436`
Grouped report: `Docs/researches/groups/group-003692-0008491b4436_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_sb.h`
Purpose: public declarations for superblock conversion, validation-related helpers, geometry setup, sync/logging, and geometry export.

Important symbols/configuration:
- Declares `xfs_sb_mount_common`, `xfs_sb_mount_rextsize`, and `xfs_mount_sb_set_rextsize` for cached geometry initialization/update.
- Exposes disk/in-core conversion helpers and feature probes like `xfs_sb_good_version`, `xfs_sb_version_to_features`.
- Exposes validation helpers relevant outside this file: `xfs_validate_stripe_geometry`, `xfs_validate_rt_geometry`, `xfs_compute_rextslog`, `xfs_compute_rgblklog`.
- `XFS_FS_GEOM_MAX_STRUCT_VER` documents current geometry export ABI version ceiling.

Dependencies/integration:
- Serves as a shared interface across mount, growfs, log, and ioctl-style geometry reporting code.

Risks:
- This header exposes low-level conversion helpers; misuse outside verified buffer paths could bypass validation sequencing.

Study notes:
- `xfs_compute_rgblklog` is the key exported helper for RT-group block addressing math and is reused when RT extent size changes.

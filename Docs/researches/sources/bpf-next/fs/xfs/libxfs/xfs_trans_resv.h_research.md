# Research: sources/bpf-next/fs/xfs/libxfs/xfs_trans_resv.h

Source group: `group-003692-0008491b4436`
Grouped report: `Docs/researches/groups/group-003692-0008491b4436_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_trans_resv.h`
Purpose: defines reservation data structures, reservation/logcount constants, and prototypes for reservation calculation helpers.

Important symbols/configuration:
- `struct xfs_trans_res` and `struct xfs_trans_resv` are the mount-cached reservation tables.
- `M_RES(mp)` is the shorthand accessor used throughout XFS.
- `XFS_DIROP_LOG_RES` / `XFS_DIROP_LOG_COUNT` compute per-directory-operation log overhead from directory and bmap geometry.
- Logcount constants define default operation chain lengths, with separate “historical reflink” constants for minimum-log-size calculations.
- Public prototypes expose both generic and RT-specific finish-reservation helpers.

Dependencies/integration:
- Filled by `xfs_trans_resv_calc`; consumed by transaction allocation and higher-level operation code.
- RT-specific finish reservation APIs align with RT rmap/refcount deferred intent processing.

Risks:
- The comment explicitly warns that reflink-specific historical logcount constants are not for runtime use.
- Many macros rely on geometry caches already being initialized.

Study notes:
- This header separates static reservation metadata from dynamic per-operation space calculations in `xfs_trans_space.*`.

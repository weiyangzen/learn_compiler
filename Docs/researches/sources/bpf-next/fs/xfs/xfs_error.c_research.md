# Research: sources/bpf-next/fs/xfs/xfs_error.c

Source group: `group-003700-687386533504`
Grouped report: `Docs/researches/groups/group-003700-687386533504_research.md`

## `sources/bpf-next/fs/xfs/xfs_error.c`
- Purpose: centralizes XFS error/corruption reporting and, in debug builds, error-tag injection via sysfs.
- Important symbols: debug errortag sysfs plumbing (`xfs_errortag_init`, `xfs_errortag_test`, `xfs_errortag_delay`, add/clear/copy helpers) and runtime reporters (`xfs_error_report`, `xfs_corruption_error`, `xfs_buf_corruption_error`, `xfs_buf_verifier_error`, `xfs_verifier_error`, `xfs_inode_verifier_error`).
- Dependencies/configuration: most injection support is `#ifdef DEBUG`; attribute tables are generated from `xfs_errortag.h`. Reporting depends on global `xfs_error_level`, mount sysfs/kobject support, and various alert/hex-dump helpers.
- Integration role: normalizes user-visible diagnostics and debug fault injection across the filesystem.
- Risks: delay injection uses `mdelay`, so even debug-only usage can stall. Reporting helpers may hex-dump corrupted buffers, which is useful but noisy.

# Research: sources/bpf-next/fs/xfs/xfs_super.h

Source group: `group-003707-8ba63c9571e9`
Grouped report: `Docs/researches/groups/group-003707-8ba63c9571e9_research.md`

## `sources/bpf-next/fs/xfs/xfs_super.h`
- Purpose: lightweight public interface for superblock-level XFS support, feature-string composition, and a few exported helpers/macros.
- Important symbols: `XFS_VERSION_STRING`, `XFS_BUILD_OPTIONS`, `XFS_WQFLAGS`, `XFS_M(sb)`, `set_posix_acl_flag(sb)`, quota init/exit stubs, and prototypes for `xfs_flush_inodes`, `xfs_set_inode_alloc`, `xfs_reinit_percpu_counters`, `xfs_debugfs_mkdir`.
- Dependencies: build-time behavior is driven by `CONFIG_XFS_QUOTA`, `CONFIG_XFS_POSIX_ACL`, `CONFIG_XFS_RT`, `CONFIG_XFS_ONLINE_SCRUB`, `CONFIG_XFS_ONLINE_REPAIR`, `CONFIG_XFS_WARN`, `CONFIG_XFS_ASSERT_FATAL`, and `DEBUG`.
- Integration role: used by mount/init code to expose build capabilities in logs and to abstract config-dependent helpers without littering call sites with ifdefs.
- Risks: `XFS_BUILD_OPTIONS` is part of user-visible module description/version output, so changing macro ordering/content alters externally visible strings.
- Study notes: `XFS_WQFLAGS` adds `WQ_SYSFS` only under `DEBUG`, which explains why some workqueue visibility differs by build.

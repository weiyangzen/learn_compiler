# Research: sources/bpf-next/fs/xfs/xfs_ioctl.h

Source group: `group-003703-0f127b3b86a1`
Grouped report: `Docs/researches/groups/group-003703-0f127b3b86a1_research.md`

## `sources/bpf-next/fs/xfs/xfs_ioctl.h`
- Purpose: local interface header for XFS ioctl support.
- Important symbols: prototypes for `xfs_ioc_swapext`, `xfs_fileattr_get`, `xfs_fileattr_set`, `xfs_file_ioctl`, `xfs_file_compat_ioctl`, and the legacy bulk formatter helpers.
- Integration/dependencies: shared by VFS-facing inode/file code and the compat ioctl layer so they can call into the same ioctl and formatter implementations.
- Risks: small header, but it defines the local linkage surface for user-visible ioctl behavior.
- Study notes: formatter helpers are exported here because compat code reuses them when native output layout is required.

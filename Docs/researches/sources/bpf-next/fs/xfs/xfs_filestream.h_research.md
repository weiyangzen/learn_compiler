# Research: sources/bpf-next/fs/xfs/xfs_filestream.h

Source group: `group-003701-d62eed701664`
Grouped report: `Docs/researches/groups/group-003701-d62eed701664_research.md`

## `sources/bpf-next/fs/xfs/xfs_filestream.h`
- Declares filestream mount/unmount hooks, deassociation, AG selection API, and `xfs_inode_is_filestream`.
- Important symbol is the inline policy helper: filestream behavior is enabled either filesystem-wide or via per-inode `XFS_DIFLAG_FILESTREAM`.
- Integration role is allocator policy selection. Study note: this header mostly exposes the policy toggle point.

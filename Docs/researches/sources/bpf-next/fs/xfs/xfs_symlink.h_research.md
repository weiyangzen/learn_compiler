# Research: sources/bpf-next/fs/xfs/xfs_symlink.h

Source group: `group-003707-8ba63c9571e9`
Grouped report: `Docs/researches/groups/group-003707-8ba63c9571e9_research.md`

## `sources/bpf-next/fs/xfs/xfs_symlink.h`
- Purpose: exports the kernel-internal symlink API for create/read/inactive cleanup.
- Important symbols: `xfs_symlink`, `xfs_readlink`, `xfs_inactive_symlink`.
- Dependencies: depends on `struct mnt_idmap`, `struct xfs_inode`, and `struct xfs_name` definitions from other XFS/VFS headers.
- Integration role: minimal declaration header consumed by other XFS codepaths that invoke symlink operations.
- Risks: none visible beyond normal API coupling; behavior details live entirely in the `.c` file.
- Study notes: useful mainly as an interface map, not as a source of policy or layout information.

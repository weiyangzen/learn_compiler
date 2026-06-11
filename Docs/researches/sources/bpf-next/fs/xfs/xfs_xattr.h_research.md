# Research: sources/bpf-next/fs/xfs/xfs_xattr.h

Source group: `group-003709-5b9a51bf9b2c`
Grouped report: `Docs/researches/groups/group-003709-5b9a51bf9b2c_research.md`

## `sources/bpf-next/fs/xfs/xfs_xattr.h`
- Purpose: small interface header for XFS xattr support.
- Important symbols: `xfs_attr_change`, `xfs_xattr_handlers`.
- Dependencies/config: depends on forward-declared `enum xfs_attr_update` and `struct xfs_da_args`, plus VFS xattr handler infrastructure.
- Integration role: exposes the transaction-aware xattr change helper and the handler array used when wiring inode operations.
- Risks: minimal; behavior is in the `.c` file.
- Study notes: useful as the top-level xattr entrypoints index.

# Research: sources/bpf-next/fs/btrfs/xattr.h

Source group: `group-003550-f6aaa663d37b`
Grouped report: `Docs/researches/groups/group-003550-f6aaa663d37b_research.md`

## `sources/bpf-next/fs/btrfs/xattr.h`
- Purpose: public xattr API for the Btrfs subtree.
- Important symbols: exported `btrfs_xattr_handlers[]` and prototypes for `btrfs_getxattr`, `btrfs_setxattr`, `btrfs_setxattr_trans`, `btrfs_listxattr`, and `btrfs_xattr_security_init`.
- Dependencies: only basic kernel types plus forward declarations for VFS objects and `btrfs_trans_handle`.
- Integration role: keeps xattr users decoupled from `xattr.c` internals while exposing the handler table used by inode/superblock setup.
- Risks/study notes: small header, but its signatures define the transaction boundary split between raw `btrfs_setxattr()` and transaction-managing `btrfs_setxattr_trans()`.

# Research: sources/bpf-next/fs/btrfs/xattr.c

Source group: `group-003550-f6aaa663d37b`
Grouped report: `Docs/researches/groups/group-003550-f6aaa663d37b_research.md`

## `sources/bpf-next/fs/btrfs/xattr.c`
- Purpose: implementation of Btrfs extended attributes: get, set/remove, list, VFS handler glue, property xattrs, and security-xattr initialization for new inodes.
- Important symbols: `btrfs_getxattr()`, `btrfs_setxattr()`, `btrfs_setxattr_trans()`, `btrfs_listxattr()`, the four `xattr_handler` instances, `btrfs_initxattrs()`, and `btrfs_xattr_security_init()`.
- Data layout details: xattrs are packed as `| btrfs_dir_item | name | data |` inside a leaf item. Reads compute the data pointer manually; updates may extend/truncate an existing leaf item or delete/reinsert one packed entry among several.
- Dependencies: VFS/xattr/security APIs, POSIX ACL/security prefixes, Btrfs tree/path/dir-item helpers, transaction handling, inode update helpers, and property validation (`btrfs_validate_prop`, `btrfs_set_prop`).
- Integration role: bridges VFS xattr operations to Btrfs dir-item storage and ensures inode metadata (`iversion`, ctime, inode item update) is updated transactionally after xattr changes.
- Risks: correctness depends on atomic replace behavior so readers never observe a missing ACL/xattr during overwrite; `-EOVERFLOW`/`-EEXIST` paths depend on matching packed dir items correctly; `current->journal_info` reuse is special-cased for security xattrs during inode creation; capability-xattr absence is cached in `BTRFS_INODE_NO_CAP_XATTR`, so flag maintenance must stay consistent.

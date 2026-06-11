# Research: sources/bpf-next/fs/ntfs/ea.c

Source group: `group-003631-5264ad7f2529`
Grouped report: `Docs/researches/groups/group-003631-5264ad7f2529_research.md`

## `sources/bpf-next/fs/ntfs/ea.c`
- Purpose: extended-attribute handling for NTFS EAs, Linux xattrs, WSL metadata EAs (`$LXUID/$LXGID/$LXMOD/$LXDEV`), and optional POSIX ACL storage via EAs.
- Important symbols: `ntfs_write_ea()`, `ntfs_ea_lookup()`, `ntfs_get_ea()`, `ntfs_set_ea()`, `ntfs_ea_get_wsl_inode()`, `ntfs_ea_set_wsl_inode()`, `ntfs_listxattr()`, `ntfs_getxattr()`, `ntfs_setxattr()`, `ntfs_new_attr_flags()`, `ntfs_xattr_handlers[]`, and ACL entry points under `CONFIG_NTFS_FS_POSIX_ACL`.
- Dependencies: NTFS attribute I/O/manipulation (`ntfs_attr_readall`, `ntfs_attr_add/remove/exist`, `ntfs_attr_iget`, `ntfs_inode_attr_pwrite`, `ntfs_attr_truncate`), VFS xattr/ACL helpers, mount flags, and inode dirtying/time update helpers.
- Integration role: maps NTFS EA storage (`AT_EA`, `AT_EA_INFORMATION`) into Linux xattr and ACL hooks, and synchronizes Unix uid/gid/mode semantics through WSL-compatible EAs.
- Risks: EA updates are multi-step (`EA_INFORMATION` and `EA`) and only partially rollback on failure, so mid-update failure can leave metadata inconsistencies. `ntfs_setxattr()` unconditionally updates ctime and marks the inode dirty even when `err` is non-zero. `ntfs_new_attr_flags()` rewrites attribute-record layout for sparse/compressed flags and is sensitive to empty/non-empty and resident/non-resident cases.
- Study notes: `ea_query_length` is treated as the authoritative in-use EA byte count; `ntfs_ea_lookup()` validates each variable-sized EA entry before comparing names. ACL support is just another EA encoding layer, with `posix_acl_{from,to}_xattr()` doing translation.

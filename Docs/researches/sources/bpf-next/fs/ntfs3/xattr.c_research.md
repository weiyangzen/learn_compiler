# Research: sources/bpf-next/fs/ntfs3/xattr.c

Source group: `group-003637-db64a674b0af`
Grouped report: `Docs/researches/groups/group-003637-db64a674b0af_research.md`

## `sources/bpf-next/fs/ntfs3/xattr.c`
- Purpose: NTFS extended-attribute and xattr bridge, plus POSIX ACL and WSL metadata support built on NTFS `ATTR_EA_INFO`/`ATTR_EA`.
- Important symbols/functions: `ntfs_read_ea()` reads and validates EA storage; `ntfs_get_ea()`, `ntfs_set_ea()`, `ntfs_list_ea()` are the core EA operations; `ntfs_getxattr()` / `ntfs_setxattr()` expose special `system.*` names for DOS flags, NTFS flags, and security descriptors; `ntfs_save_wsl_perm()` / `ntfs_get_wsl_perm()` persist `$LX*` metadata; under `CONFIG_NTFS3_FS_POSIX_ACL`, ACLs are serialized through EA names matching Linux ACL xattrs.
- Dependencies/integration: uses inode attribute search/update helpers, run loading for nonresident EA data, security-id lookup/insertion, and VFS xattr/ACL APIs.
- Risks and study notes: updates span both `ATTR_EA_INFO` and `ATTR_EA`, and may resize the EA attribute before rewriting data; corrupted EA payloads mark the volume dirty; the empty-prefix xattr handler means ordinary xattr names are passed directly into NTFS EA storage.

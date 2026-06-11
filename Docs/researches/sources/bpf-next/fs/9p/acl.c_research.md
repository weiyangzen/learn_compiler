# Research: sources/bpf-next/fs/9p/acl.c

Source group: `group-003522-0047ed65553f`
Grouped report: `Docs/researches/groups/group-003522-0047ed65553f_research.md`

## `sources/bpf-next/fs/9p/acl.c`
- Purpose: POSIX ACL plumbing for 9P2000.L/client-access mode: fetches ACL xattrs, caches them on inode instantiation, serves VFS get/set hooks, and updates ACLs on chmod/create.
- Dependencies/integration: depends on xattr helpers, fid lookup, VFS ACL helpers, and `v9fs_vfs_setattr_dotl()`. Risks/study notes: behavior intentionally changes with mount flags; only `access=client` plus `V9FS_POSIX_ACL` gets client-side cached ACL semantics, otherwise ACL operations pass through to server xattrs.

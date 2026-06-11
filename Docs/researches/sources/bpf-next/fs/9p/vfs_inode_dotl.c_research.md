# Research: sources/bpf-next/fs/9p/vfs_inode_dotl.c

Source group: `group-003522-0047ed65553f`
Grouped report: `Docs/researches/groups/group-003522-0047ed65553f_research.md`

## `sources/bpf-next/fs/9p/vfs_inode_dotl.c`
- Purpose: 9P2000.L-specific inode operations using dotl attribute/open/create/link/symlink/mknod APIs and optional ACL propagation.
- Dependencies/integration: dotl inode population uses `p9_client_getattr_dotl()` and can cache ACLs on inode instantiation; VFS ops install xattr and ACL hooks unavailable in legacy mode. Risks/study notes: this is the richer Unix semantics path, but it still gates behavior on mount cache/access policy; create/mkdir/mknod all thread default ACL inheritance through `v9fs_acl_mode()`.

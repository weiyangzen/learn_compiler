# Research: sources/bpf-next/fs/9p/xattr.c

Source group: `group-003522-0047ed65553f`
Grouped report: `Docs/researches/groups/group-003522-0047ed65553f_research.md`

## `sources/bpf-next/fs/9p/xattr.c`
- Purpose: generic xattr transport for 9P, including direct fid-based get/set, dentry-based wrappers, listxattr, and VFS xattr handlers for user/trusted/security namespaces.
- Dependencies/integration: built on `p9_client_xattrwalk()` / `xattrcreate()` plus ordinary 9P read/write, and reused by ACL code. Risks/study notes: xattr read first walks to a synthetic attr fid, so size probing and `-ERANGE` behavior are explicit protocol work, not VFS defaults.

# Research: sources/bpf-next/fs/9p/vfs_inode.c

Source group: `group-003522-0047ed65553f`
Grouped report: `Docs/researches/groups/group-003522-0047ed65553f_research.md`

## `sources/bpf-next/fs/9p/vfs_inode.c`
- Purpose: non-dotl inode operations and inode construction: mode conversion, qid-based iget, create/unlink/rename/setattr/getattr, symlink/mknod/link helpers, and stat-to-inode refresh.
- Dependencies/integration: ties VFS inode methods to `p9_client_*` requests and to fid/xattr/ACL subsystems where applicable. Risks/study notes: many semantics differ by protocol flavor; legacy and `.u` paths emulate richer Unix objects through extension strings and `wstat`, which is a compatibility hotspot.

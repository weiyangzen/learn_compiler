# Research: sources/bpf-next/fs/9p/fid.c

Source group: `group-003522-0047ed65553f`
Grouped report: `Docs/researches/groups/group-003522-0047ed65553f_research.md`

## `sources/bpf-next/fs/9p/fid.c`
- Purpose: fid lifecycle and lookup layer: attaches fids to dentries/inodes, searches per-user/per-open lists, and constructs missing fids by walking from parent or root.
- Dependencies/integration: central dependency for almost every 9P VFS path; uses rename semaphore to stabilize multi-component walks during rename. Risks/study notes: dentry and inode cache linkage is lock-sensitive; `v9fs_fid_lookup_with_uid()` has the key semantic split between reusing cached fids and issuing new attaches/walks.

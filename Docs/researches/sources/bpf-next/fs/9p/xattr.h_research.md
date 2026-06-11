# Research: sources/bpf-next/fs/9p/xattr.h

Source group: `group-003522-0047ed65553f`
Grouped report: `Docs/researches/groups/group-003522-0047ed65553f_research.md`

## `sources/bpf-next/fs/9p/xattr.h`
- Purpose: xattr interface header for 9P handlers and helper functions.
- Dependencies/integration: shared by xattr, ACL, and dotl inode code. Study note: the header exposes both fid-centric and dentry-centric APIs, reflecting the split between transport code and VFS hooks.

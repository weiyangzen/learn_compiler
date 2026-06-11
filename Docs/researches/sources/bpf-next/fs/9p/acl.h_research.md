# Research: sources/bpf-next/fs/9p/acl.h

Source group: `group-003522-0047ed65553f`
Grouped report: `Docs/researches/groups/group-003522-0047ed65553f_research.md`

## `sources/bpf-next/fs/9p/acl.h`
- Purpose: ACL interface header with real declarations under `CONFIG_9P_FS_POSIX_ACL` and no-op/NULL fallbacks otherwise.
- Dependencies/integration: included by inode-dotl and core VFS code to compile out ACL support cleanly. Study note: the fallback macros wire inode-op slots to `NULL`, so feature detection is compile-time, not runtime.

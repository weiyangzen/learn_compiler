# Research: sources/bpf-next/fs/9p/Makefile

Source group: `group-003522-0047ed65553f`
Grouped report: `Docs/researches/groups/group-003522-0047ed65553f_research.md`

## `sources/bpf-next/fs/9p/Makefile`
- Purpose: builds the 9P filesystem from VFS, xattr, fid, and optional cache/ACL components.
- Dependencies/integration: `CONFIG_9P_FSCACHE` adds `cache.o`; `CONFIG_9P_FS_POSIX_ACL` adds `acl.o`. Study note: the split maps cleanly to protocol/core (`v9fs*.o`, `fid.o`) versus optional policy features.

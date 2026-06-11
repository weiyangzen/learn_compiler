# Research: sources/bpf-next/fs/9p/v9fs_vfs.h

Source group: `group-003522-0047ed65553f`
Grouped report: `Docs/researches/groups/group-003522-0047ed65553f_research.md`

## `sources/bpf-next/fs/9p/v9fs_vfs.h`
- Purpose: shared VFS-facing declarations, constants, inode helpers, and request-operation exports.
- Dependencies/integration: binds together the split implementation files, especially netfs address-space ops and inode population/refresh logic. Study note: `v9fs_i_size_write()` contains the 32-bit locking nuance for safe `i_size` updates.

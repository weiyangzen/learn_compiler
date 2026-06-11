# Research: sources/bpf-next/fs/jfs/file.c

Source group: `group-003599-93802da2ac4f`
Grouped report: `Docs/researches/groups/group-003599-93802da2ac4f_research.md`

## `sources/bpf-next/fs/jfs/file.c`
- Purpose: regular-file inode/file operations for JFS. Important functions are `jfs_fsync()`, `jfs_open()`, `jfs_release()`, and `jfs_setattr()`, plus the exported `jfs_file_inode_operations` and `jfs_file_operations`.
- Dependencies/integration/risk: integrates quota, ACL/xattr hooks, journal commit (`jfs_commit_inode`, `jfs_flush_journal`), truncation, and active allocation-group accounting via `ji->active_ag`. Study note: the AG tracking in open/release feeds block allocator heuristics in `jfs_dmap.c`; missed cleanup would distort placement decisions.

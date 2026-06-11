# Research: sources/bpf-next/fs/ocfs2/sysfile.c

Source group: `group-003647-08aa17123e39`
Grouped report: `Docs/researches/groups/group-003647-08aa17123e39_research.md`

## `sources/bpf-next/fs/ocfs2/sysfile.c`
- Purpose: lookup and cache OCFS2 system-file inodes, both global and per-slot local ones.
- Main flow: `ocfs2_get_system_file_inode()` first consults cached pointers in `osb->global_system_inodes` or lazily allocated `osb->local_system_inodes`; on cache miss it resolves the system-file name in `osb->sys_root_inode`, looks up the block number, and `iget`s the inode.
- Important symbols: `is_global_system_inode()`, `get_local_system_inode()`, `_ocfs2_get_system_file_inode()`, and the `system_file_mutex`-guarded cache population path.
- Dependencies: system-file naming, directory lookup, inode instantiation, and optional lockdep class assignment for system-inode cluster locks.
- Integration role: central service used all over mount, allocation, journal, quota, and recovery code whenever a reserved OCFS2 metadata inode is needed.
- Risks: lazy allocation failure for `local_system_inodes` degrades to uncached lookup instead of hard failure; cache lifetime is refcount-based and must be paired with `ocfs2_release_system_inodes()`; lockdep special-casing for some inode types means those locks intentionally lose normal dependency tracking.

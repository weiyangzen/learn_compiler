# Research: sources/bpf-next/fs/jfs/jfs_inode.h

Source group: `group-003600-1893ae904872`
Grouped report: `Docs/researches/groups/group-003600-1893ae904872_research.md`

## `sources/bpf-next/fs/jfs/jfs_inode.h`
- Purpose: declares the inode-facing JFS API: allocation, commit/writeback, truncation, ioctl/fileattr, export operations, and inode/file operation tables.
- Important symbols: `ialloc`, `jfs_commit_inode`, `jfs_write_inode`, `jfs_evict_inode`, `jfs_truncate[_nolock]`, `jfs_set_inode_flags`, `jfs_get_block`, exported ops tables for dir/file/symlink.
- Dependencies: this header is an interface boundary between inode/VFS code and the rest of JFS.
- Integration role: callers elsewhere include this to invoke inode lifecycle functions and attach operation tables.
- Risks: no implementation here, but the declarations show the module surface area; mismatches with implementations would be build-visible.

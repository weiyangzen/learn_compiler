# Research: sources/bpf-next/fs/bfs/inode.c

Source group: `group-003527-f9383563b8be`
Grouped report: `Docs/researches/groups/group-003527-f9383563b8be_research.md`

## `sources/bpf-next/fs/bfs/inode.c`
- Purpose: BFS mount/superblock handling, inode cache, inode read/write/eviction, and filesystem registration.
- Key symbols: `bfs_iget()`, `bfs_write_inode()`, `bfs_evict_inode()`, `bfs_fill_super()`, `bfs_statfs()`, `bfs_alloc_inode()/free_inode()`, `bfs_sops`, `bfs_fs_type`.
- Dependencies/integration: consumes disk structs from `<linux/bfs_fs.h>`, uses `bfs_lock` plus inode bitmap/free-block accounting in `bfs_sb_info`, and plugs into `get_tree_bdev()`.
- Risks/study notes: mount-time scan reconstructs free inode/block state by walking every on-disk inode; root and file inodes are distinguished by `i_vtype`; study the corruption checks in `bfs_fill_super()` and the cleanup/accounting path in `bfs_evict_inode()`.

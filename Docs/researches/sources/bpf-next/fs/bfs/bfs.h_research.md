# Research: sources/bpf-next/fs/bfs/bfs.h

Source group: `group-003527-f9383563b8be`
Grouped report: `Docs/researches/groups/group-003527-f9383563b8be_research.md`

## `sources/bpf-next/fs/bfs/bfs.h`
- Purpose: core BFS in-memory structs, helpers, and cross-file declarations.
- Key symbols: `BFS_MAX_LASTI`, `struct bfs_sb_info`, `struct bfs_inode_info`, `BFS_SB()`, `BFS_I()`, `printf` debug/error macro, external op declarations.
- Dependencies/integration: wraps UAPI/disk definitions from `<linux/bfs_fs.h>` and exposes shared lock/bitmap state across `inode.c`, `dir.c`, and `file.c`.
- Risks/study notes: comment documents an important filesystem invariant mismatch: theoretical 512 inodes vs practically fillable 511.

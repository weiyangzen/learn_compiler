# Research: sources/bpf-next/fs/bfs/dir.c

Source group: `group-003527-f9383563b8be`
Grouped report: `Docs/researches/groups/group-003527-f9383563b8be_research.md`

## `sources/bpf-next/fs/bfs/dir.c`
- Purpose: BFS directory iteration and namespace mutation (`create`, `lookup`, `link`, `unlink`, `rename`).
- Key symbols: `bfs_readdir()`, `bfs_fsync()`, `bfs_create()`, `bfs_lookup()`, `bfs_link()`, `bfs_unlink()`, `bfs_rename()`, `bfs_add_entry()`, `bfs_find_entry()`, `bfs_dir_operations`, `bfs_dir_inops`.
- Dependencies/integration: uses fixed-size `struct bfs_dirent` arrays on disk, serializes almost everything with `info->bfs_lock`, and tracks metadata buffer heads through `mmb_*` helpers.
- Risks/study notes: directories are linear scans over fixed-size dirents, so scale is bounded by design; correctness depends on the global lock and on keeping `dir->i_size` aligned to `BFS_DIRENT_SIZE`.

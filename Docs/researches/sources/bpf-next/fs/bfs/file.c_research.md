# Research: sources/bpf-next/fs/bfs/file.c

Source group: `group-003527-f9383563b8be`
Grouped report: `Docs/researches/groups/group-003527-f9383563b8be_research.md`

## `sources/bpf-next/fs/bfs/file.c`
- Purpose: BFS regular-file I/O mapping and write-time contiguous block allocation/migration.
- Key symbols: `bfs_file_operations`, `bfs_get_block()`, `bfs_move_block()`, `bfs_move_blocks()`, `bfs_writepages()`, `bfs_read_folio()`, `bfs_write_begin()`, `bfs_bmap()`, `bfs_aops`.
- Dependencies/integration: relies on contiguous extent model stored as `i_sblock`..`i_eblock`, global `bfs_lock`, and generic block helpers (`mpage_writepages`, `block_write_begin`, `generic_block_bmap`).
- Risks/study notes: extending a non-tail file can relocate the whole file to the current filesystem end, which is simple but heavy; comment notes an assumption that inode block accounting cannot race with writeback while relocation occurs.

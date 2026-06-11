# Research: sources/bpf-next/fs/qnx4/dir.c

Source group: `group-003654-7c32b4f5f79d`
Grouped report: `Docs/researches/groups/group-003654-7c32b4f5f79d_research.md`

## `sources/bpf-next/fs/qnx4/dir.c`
- Purpose: implements directory iteration for QNX4.
- Important symbols: `qnx4_readdir()` maps directory file offsets to blocks via `qnx4_block_map()`, interprets each slot as `union qnx4_directory_entry`, uses `get_entry_fname()`, and emits entries with `dir_emit()`.
- Dependencies/config: depends on directory-entry layout helpers from `qnx4.h` and lookup op `qnx4_lookup`.
- Integration role: user-visible readdir path for mounted QNX4 directories.
- Risks: inode number reconstruction differs for inline entries vs link entries; I/O errors terminate the scan quietly by returning `0`.
- Study notes: the code walks fixed-size directory entries, not variable-length records; `ctx->pos` is advanced in directory-entry units.

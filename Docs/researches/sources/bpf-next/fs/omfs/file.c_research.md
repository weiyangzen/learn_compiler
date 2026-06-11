# Research: sources/bpf-next/fs/omfs/file.c

Source group: `group-003648-9f5d130383d8`
Grouped report: `Docs/researches/groups/group-003648-9f5d130383d8_research.md`

## `sources/bpf-next/fs/omfs/file.c`
- Purpose: OMFS regular-file block mapping, extent-table growth/shrink, address-space ops, and truncate/setattr support.
- Important symbols: `omfs_make_empty_table` initializes an extent table with a terminator; `omfs_shrink_inode` frees all extents for truncate-to-zero; `omfs_grow_extent` appends data either by extending the last run or allocating a new run; `omfs_get_block` is the block-mapping callback used by read/write/bmap.
- Data model: file extents live inside the inode block at `OMFS_EXTENT_START`, optionally followed by continuation tables at `OMFS_EXTENT_CONT`; the last extent entry is a terminator/sentinel.
- Dependencies: uses bitmap allocator APIs from `bitmap.c`, structural validation from `omfs_is_bad`, and generic block helpers (`block_read_full_folio`, `mpage_*`, `block_write_begin`, `generic_block_bmap`).
- Integration role: exposes OMFS files through standard page-cache buffered I/O.
- Risks: continuation extent-block creation is explicitly unimplemented (`TODO`), so files can fail growth once the first extent table fills; truncation only supports size 0; no hole support; error handling in allocation paths can leave partially grown metadata dirty in memory until writeback.
- Study notes: `find_block()` is the core logical-to-physical translator. Understanding the terminator convention explains both growth and shrink behavior.

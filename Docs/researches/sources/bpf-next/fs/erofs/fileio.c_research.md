# Research: sources/bpf-next/fs/erofs/fileio.c

Source group: `group-003563-2625d678d197`
Grouped report: `Docs/researches/groups/group-003563-2625d678d197_research.md`

## `sources/bpf-next/fs/erofs/fileio.c`
- Purpose: read path for file-backed EROFS images, using async `kiocb` reads instead of block devices.
- Important symbols: `struct erofs_fileio_rq`, `erofs_fileio_scan_folio()`, `erofs_fileio_read_folio()`, `erofs_fileio_readahead()`, `erofs_fileio_bio_alloc()/submit_bio()`, and `erofs_fileio_aops`.
- Dependencies/integration: reuses `erofs_map_blocks()` and `erofs_map_dev()` to turn inode offsets into backing-file reads. Uses online-folio refcounting from `data.c` to finish folios after async completion.
- Risks: batching logic must split requests when device id or physical address continuity changes, or when `bio_add_folio()` fills. Mixed META/HOLE/MAPPED extents inside a folio are handled in one scan and are easy to get wrong.
- Study notes: this is the alternative to block-device iomap reads. It keeps the same logical mapping layer but swaps in VFS-backed async I/O.

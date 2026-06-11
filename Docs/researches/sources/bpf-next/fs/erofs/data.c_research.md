# Research: sources/bpf-next/fs/erofs/data.c

Source group: `group-003563-2625d678d197`
Grouped report: `Docs/researches/groups/group-003563-2625d678d197_research.md`

## `sources/bpf-next/fs/erofs/data.c`
- Purpose: metadata-buffer access, logical-to-physical mapping, device mapping, folio completion tracking, iomap support, read/readahead, DAX mmap, direct I/O, and llseek.
- Important symbols: `erofs_bread()/erofs_read_metabuf()`, `erofs_map_blocks()`, `erofs_map_dev()`, online-folio helpers, `erofs_iomap_ops`, `erofs_aops`, `erofs_file_fops`, and DAX helpers.
- Dependencies/integration: this is the main uncompressed-data path. It depends on `internal.h` structures (`erofs_sb_info`, `erofs_inode`, device table, real-inode indirection) and feeds iomap consumers (`fiemap`, buffered read, DIO, DAX).
- Risks: `erofs_map_blocks()` has several format branches (flat, inline, chunk-based) and metadata-vs-data distinctions; inline/meta mappings must stay within one block. Online-folio completion packs refcount/error/dirty bits into `folio->private`, which is subtle.
- Study notes: understand three layers: metadata fetch (`erofs_bread`), inode logical mapping (`erofs_map_blocks`), and backend-device resolution (`erofs_map_dev`). Everything else is built on top.

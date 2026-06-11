# Research: sources/bpf-next/fs/squashfs/block.c

Source group: `group-003673-5cad9c738ca1`
Grouped report: `Docs/researches/groups/group-003673-5cad9c738ca1_research.md`

## `sources/bpf-next/fs/squashfs/block.c`
- Purpose: low-level block I/O and decompression entry point for both metadata and data blocks.
- Important symbols: `squashfs_read_data()` is the core read path; `squashfs_bio_read()` builds BIOs over page-cache or newly allocated pages; `copy_bio_to_actor()` handles uncompressed copies; `squashfs_bio_read_cached()` opportunistically inserts pages into `cache_mapping`.
- Dependencies: block layer (`bio`, `block_device`), page cache/folios, `squashfs_page_actor`, `msblk->thread_ops`, and compression flags/macros from `squashfs_fs.h`.
- Integration role: all higher-level metadata/file/xattr readers funnel through this file. It is the bridge from on-disk compressed extents to decompressed buffers/pages.
- Risks: heavy correctness dependence on offset/length arithmetic and metadata-header parsing; `cache_mapping` caching has special-case behavior when device block size equals page size; decompression failures can escalate to `panic()` if `panic_on_errors` is set.
- Study notes: metadata reads first fetch a 2-byte length header, while data-block sizes are supplied externally in inode block lists.

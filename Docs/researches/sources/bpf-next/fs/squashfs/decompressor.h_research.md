# Research: sources/bpf-next/fs/squashfs/decompressor.h

Source group: `group-003673-5cad9c738ca1`
Grouped report: `Docs/researches/groups/group-003673-5cad9c738ca1_research.md`

## `sources/bpf-next/fs/squashfs/decompressor.h`
- Purpose: defines the codec backend ABI used by SquashFS.
- Important symbols: `struct squashfs_decompressor` with `init`, `comp_opts`, `free`, `decompress`, metadata fields `id`, `name`, `alloc_buffer`, `supported`; inline `squashfs_comp_opts()`.
- Dependencies: `struct bio`, `struct squashfs_sb_info`, `struct squashfs_page_actor`.
- Integration role: shared contract between `decompressor.c`, thread-policy wrappers, `page_actor`, and codec-specific wrappers.
- Risks: the `alloc_buffer` flag is semantically important for direct-to-page-cache decompression because page actors may need temporary holes filled.
- Study notes: the backend’s `decompress()` takes an already-prepared BIO and writes through a page actor rather than returning an allocated buffer.

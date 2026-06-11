# Research: sources/bpf-next/fs/squashfs/zlib_wrapper.c

Source group: `group-003673-5cad9c738ca1`
Grouped report: `Docs/researches/groups/group-003673-5cad9c738ca1_research.md`

## `sources/bpf-next/fs/squashfs/zlib_wrapper.c`
- Purpose: zlib codec backend.
- Important symbols: `zlib_init()` allocates a zlib workspace; `zlib_uncompress()` incrementally inflates BIO input into actor pages; `squashfs_zlib_comp_ops`.
- Dependencies: kernel zlib API, vmalloc workspace, page actors.
- Integration role: default codec backend for standard SquashFS images.
- Risks: `zlib_inflateInit()`/`inflateEnd()` lifecycle must stay balanced per decompression call; `alloc_buffer = 1` means direct-page mode may rely on temp buffers for skipped pages.
- Study notes: unlike XZ, there are no filesystem-specific compression options here.

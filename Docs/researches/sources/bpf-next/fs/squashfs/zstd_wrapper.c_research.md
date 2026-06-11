# Research: sources/bpf-next/fs/squashfs/zstd_wrapper.c

Source group: `group-003673-5cad9c738ca1`
Grouped report: `Docs/researches/groups/group-003673-5cad9c738ca1_research.md`

## `sources/bpf-next/fs/squashfs/zstd_wrapper.c`
- Purpose: Zstandard codec backend.
- Important symbols: `struct workspace`, `zstd_init()` allocating a reusable dstream workspace sized by max(block size, metadata size), `zstd_uncompress()` using `zstd_decompress_stream()`.
- Dependencies: kernel zstd API, vmalloc workspace, page actors.
- Integration role: registered as `squashfs_zstd_comp_ops`.
- Risks: output accounting is subtle (`total_out` adjusted around `out_buf.pos` each iteration); like zlib/XZ it sets `alloc_buffer = 1`.
- Study notes: workspace is reused across calls, but the actual `zstd_dstream` is reinitialized for each decompression.

# Research: sources/bpf-next/fs/squashfs/lzo_wrapper.c

Source group: `group-003673-5cad9c738ca1`
Grouped report: `Docs/researches/groups/group-003673-5cad9c738ca1_research.md`

## `sources/bpf-next/fs/squashfs/lzo_wrapper.c`
- Purpose: LZO codec backend.
- Important symbols: `lzo_init()/lzo_free()`, `lzo_uncompress()` using `lzo1x_decompress_safe`.
- Dependencies: kernel LZO API, vmalloc’d input/output buffers, page actors.
- Integration role: registered as `squashfs_lzo_comp_ops`.
- Risks: like LZ4, it copies BIO contents into a contiguous temporary input buffer first; decompression returns `-EIO` on any LZO failure without finer classification.
- Study notes: unlike LZ4/XZ, there is no compressor-options parser here.

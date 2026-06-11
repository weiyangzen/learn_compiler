# Research: sources/bpf-next/drivers/block/zram/backend_lzorle.c

Source group: `group-001070-f6bc5fc3ca24`
Grouped report: `Docs/researches/groups/group-001070-f6bc5fc3ca24_research.md`

## `sources/bpf-next/drivers/block/zram/backend_lzorle.c`
Purpose: zcomp backend for LZO-RLE, which is also the default compressor in Kconfig unless reconfigured. Important symbols: `lzorle_create()/destroy()` mirror LZO workspace handling, `lzorle_compress()` calls `lzorle1x_1_compress`, `lzorle_decompress()` falls back to `lzo1x_decompress_safe`, and `backend_lzorle` is named `"lzo-rle"`. Dependencies/integration: same LZO library family as plain LZO, surfaced through the common `zcomp_ops`.

Risks/study notes: behavior is intentionally parallel to `backend_lzo.c`, making it a good baseline when comparing backend adapters. Like LZO, it passes through library status codes directly.

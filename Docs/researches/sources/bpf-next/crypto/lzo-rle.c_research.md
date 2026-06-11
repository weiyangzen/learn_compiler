# Research: sources/bpf-next/crypto/lzo-rle.c

Source group: `group-000973-646696b157fc`
Grouped report: `Docs/researches/groups/group-000973-646696b157fc_research.md`

## `sources/bpf-next/crypto/lzo-rle.c`
Purpose: synchronous compression wrapper for the LZO-RLE variant. Important symbols: `lzorle_alloc_ctx()` uses `kvmalloc(LZO1X_MEM_COMPRESS)`, compression calls `lzorle1x_1_compress_safe()`, decompression calls generic `lzo1x_decompress_safe()`. Dependencies: `linux/lzo.h` and `scomp` registration. Integration role: exposes `"lzo-rle"` to the crypto compression API. Risks/study notes: size conversions go through `size_t tmp_len`, explicitly noting 64-bit width differences.

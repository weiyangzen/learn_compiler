# Research: sources/bpf-next/crypto/lz4.c

Source group: `group-000973-646696b157fc`
Grouped report: `Docs/researches/groups/group-000973-646696b157fc_research.md`

## `sources/bpf-next/crypto/lz4.c`
Purpose: registers LZ4 as a synchronous compression (`scomp`) algorithm. Important symbols: `lz4_alloc_ctx()` allocates `LZ4_MEM_COMPRESS`, `__lz4_compress_crypto()` uses `LZ4_compress_default()`, and decompression uses `LZ4_decompress_safe()`. Dependencies: `linux/lz4.h`, vmalloc/vfree, and `crypto/internal/scompress.h`. Integration role: exposes `cra_name = "lz4"` / `cra_driver_name = "lz4-scomp"` to the crypto compression layer. Risks/study notes: compression failure maps to `-EINVAL`; decompression ignores the stream context.

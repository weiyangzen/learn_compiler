# Research: sources/bpf-next/crypto/deflate.c

Source group: `group-000971-9686189d5257`
Grouped report: `Docs/researches/groups/group-000971-9686189d5257_research.md`

## `sources/bpf-next/crypto/deflate.c`
- Purpose: registers a virtual-memory async compression algorithm `"deflate"` backed by zlib, intended primarily for IPCOMP-style use.
- Important symbols/configuration: `deflate_stream` embeds `z_stream_s` plus flexible workspace; `deflate_streams` centralizes per-CPU/per-context stream allocation; `deflate_compress_one()` and `deflate_decompress_one()` drive `acomp_walk`; zlib uses raw-deflate window bits (`-DEFLATE_DEF_WINBITS`).
- Dependencies/integration: depends on `crypto/internal/acompress.h`, `acomp_walk_*` iterators, zlib workspace sizing/init calls, and module-level stream lifetime via `crypto_acomp_alloc_streams()`/`free_streams()`.
- Risks/study notes: output-space exhaustion is surfaced as `-ENOSPC`; compression/decompression init errors are collapsed to `-EINVAL`; stream objects are reused under crypto acomp stream locking, so zlib state lifetime is per borrowed stream; study the walk loops to understand partial src/dst handling.

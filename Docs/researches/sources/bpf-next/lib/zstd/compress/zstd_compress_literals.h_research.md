# Research: sources/bpf-next/lib/zstd/compress/zstd_compress_literals.h

Source group: `group-003991-315c808d1294`
Grouped report: `Docs/researches/groups/group-003991-315c808d1294_research.md`

## `sources/bpf-next/lib/zstd/compress/zstd_compress_literals.h`
- Purpose: small internal header exposing literals-section compression entry points.
- Important symbols/configuration: `ZSTD_noCompressLiterals()`, `ZSTD_compressRleLiteralsBlock()`, `ZSTD_compressLiterals()`. The API documents workspace alignment and minimum workspace size requirements.
- Dependencies: includes `zstd_compress_internal.h` for `ZSTD_hufCTables_t` and helpers like `ZSTD_minGain()`.
- Integration role: used by higher-level block encoders, especially superblock splitting, to share one literals encoder across normal and sub-block paths.
- Risks: contracts are caller-enforced, especially “all bytes identical” for the RLE path and workspace alignment/size for Huffman compression.
- Study notes: this file is mostly useful as the narrow interface surface; real behavior lives in `zstd_compress_literals.c`.

# Research: sources/bpf-next/lib/zstd/compress/zstd_compress_literals.c

Source group: `group-003991-315c808d1294`
Grouped report: `Docs/researches/groups/group-003991-315c808d1294_research.md`

## `sources/bpf-next/lib/zstd/compress/zstd_compress_literals.c`
- Purpose: implements literals-section encoding for raw, RLE, and Huffman-compressed literals blocks.
- Important symbols/configuration: `ZSTD_noCompressLiterals()`, `ZSTD_compressRleLiteralsBlock()`, `ZSTD_compressLiterals()`, local `allBytesIdentical()`, and `ZSTD_minLiteralsToCompress()` heuristic. Header size is derived from literal size and encoding mode; `singleStream` is forced for small inputs or reused tables.
- Dependencies: uses declarations from `zstd_compress_literals.h`, which in turn depends on compressor internals and HUF tables/types. Compression path uses `HUF_compress1X_repeat()` / `HUF_compress4X_repeat()` and flags derived from strategy, BMI2 availability, and “suspect uncompressible” hints.
- Integration role: called by block/superblock logic to encode literal payloads while updating `nextHuf` state for later reuse. It is a key boundary between matchfinding/sequence generation and final block formatting.
- Risks: ambiguous `cLitSize == 1` is resolved with an explicit identical-byte scan; if Huffman compression is weak or errors, code silently falls back to raw literals. Header packing depends on size class, so callers must provide enough destination headroom.
- Study notes: the main behavior is “optimistic compress, then fallback”. Pay attention to how `prevHuf->repeatMode` biases both minimum-compressibility threshold and reuse of prior Huffman tables.

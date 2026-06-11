# Research: sources/bpf-next/lib/zstd/compress/zstd_compress_superblock.c

Source group: `group-003991-315c808d1294`
Grouped report: `Docs/researches/groups/group-003991-315c808d1294_research.md`

## `sources/bpf-next/lib/zstd/compress/zstd_compress_superblock.c`
- Purpose: compresses a “super block” into multiple zstd sub-blocks when `targetCBlockSize` is enabled, reusing shared entropy across sub-blocks.
- Important symbols/configuration: `ZSTD_compressSubBlock_literal()`, `ZSTD_compressSubBlock_sequences()`, `ZSTD_compressSubBlock()`, `ZSTD_estimateSubBlockSize*()`, `sizeBlockSequences()`, `ZSTD_compressSubBlock_multi()`, `ZSTD_compressSuperBlock()`.
- Dependencies: relies on entropy metadata from `ZSTD_buildBlockEntropyStats()`, literals/sequence encoders, histogram helpers, and sequence-length decoding from `ZSTD_getSequenceLength()`.
- Integration role: this is the adaptive block-splitting layer above normal block encoding. It decides when to emit multiple compressed blocks, when to reuse repeat entropy, and when to fall back to raw sub-blocks or a final uncompressed tail.
- Risks: size estimation is heuristic and can bail out entirely if estimated compressed size exceeds source size; entropy may be written only once, so failure to write required sequence entropy forces full fallback. The file also contains explicit compatibility workarounds for older zstd decoders when sequence metadata/bitstreams are too short.
- Study notes: follow the split pipeline as: estimate whole-block cost -> partition by estimated budget -> compress first successful block with entropy -> later blocks use repeat mode. The repcode-rebuild path after emitting an uncompressed tail is easy to miss and important for state continuity.

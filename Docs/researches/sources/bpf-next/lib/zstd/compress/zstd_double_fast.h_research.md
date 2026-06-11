# Research: sources/bpf-next/lib/zstd/compress/zstd_double_fast.h

Source group: `group-003991-315c808d1294`
Grouped report: `Docs/researches/groups/group-003991-315c808d1294_research.md`

## `sources/bpf-next/lib/zstd/compress/zstd_double_fast.h`
- Purpose: declares the double-fast matchfinder API and maps it to strategy-selection macros.
- Important symbols/configuration: `ZSTD_fillDoubleHashTable()`, `ZSTD_compressBlock_doubleFast()`, `ZSTD_compressBlock_doubleFast_dictMatchState()`, `ZSTD_compressBlock_doubleFast_extDict()`, plus `ZSTD_COMPRESSBLOCK_DOUBLEFAST*` macro aliases.
- Dependencies: includes `../common/mem.h` and `zstd_compress_internal.h`.
- Integration role: lets the rest of the compressor refer to double-fast implementations uniformly, while allowing the entire feature to compile out under `ZSTD_EXCLUDE_DFAST_BLOCK_COMPRESSOR`.
- Risks: macro-to-`NULL` substitution under exclusion means callers must be prepared for missing implementations at compile-time selection points.
- Study notes: useful mainly for understanding how compressor families are wired into dispatch tables.

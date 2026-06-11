# Research: sources/bpf-next/lib/zstd/compress/zstd_double_fast.c

Source group: `group-003991-315c808d1294`
Grouped report: `Docs/researches/groups/group-003991-315c808d1294_research.md`

## `sources/bpf-next/lib/zstd/compress/zstd_double_fast.c`
- Purpose: implements the double-hash “double fast” matchfinders for normal, attached-dictionary (`dictMatchState`), and external-dictionary (`extDict`) modes.
- Important symbols/configuration: `ZSTD_fillDoubleHashTable*()`, `ZSTD_compressBlock_doubleFast_*_generic()`, generated wrappers via `ZSTD_GEN_DFAST_FN`, and public dispatchers `ZSTD_compressBlock_doubleFast*()`. Uses two tables: `hashTable` for long matches and `chainTable` as the secondary small hash.
- Dependencies: depends heavily on `zstd_compress_internal.h` helpers for hashing, counting, repcodes, window limits, and tagged short-cache support. Header side is in `zstd_double_fast.h`.
- Integration role: one of the strategy-specific block compressors returned by higher-level selection logic. It populates `SeqStore_t` directly and updates repcodes for later blocks.
- Risks: extremely branch/pointer sensitive code with intentional underflow loops, speculative/dummy addresses to avoid unpredictable branches, and complex dictionary index translation. Saved repcode restoration when offsets temporarily fall outside the valid window is correctness-critical.
- Study notes: compare the three generic variants rather than all generated wrappers. The main differences are how candidate indices are validated and whether dictionary tags (`ZSTD_SHORT_CACHE_TAG_BITS`) are used to avoid expensive dictionary loads.

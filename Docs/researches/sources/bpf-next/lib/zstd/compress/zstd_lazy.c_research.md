# Research: sources/bpf-next/lib/zstd/compress/zstd_lazy.c

Source group: `group-003992-410e810a110b`
Grouped report: `Docs/researches/groups/group-003992-410e810a110b_research.md`

## `sources/bpf-next/lib/zstd/compress/zstd_lazy.c`
Purpose: implements Zstd’s greedy/lazy-family block compressors plus their match finders. The file covers three search backends: hash chain (`ZSTD_HcFindBestMatch`), binary tree / DUBT (`ZSTD_BtFindBestMatch`, `ZSTD_DUBT_*`), and SIMD row-hash (`ZSTD_RowFindBestMatch`), then plugs them into lazy parse loops (`ZSTD_compressBlock_lazy_generic()` and `_extDict_generic()`).

Important symbols/configuration:
- `kLazySkippingStep` gates `ms->lazySkipping`, a speed mode that stops inserting every position once scans get sparse.
- Dedicated dictionary search is built around `ZSTD_dedicatedDictSearch_lazy_loadDictionary()` and `ZSTD_dedicatedDictSearch_lazy_search()`, using oversized hash buckets defined in `zstd_lazy.h`.
- Row-hash mode uses `ms->tagTable`, `ms->hashCache`, `ms->rowHashLog`, `ms->hashSalt`, `ZSTD_ROW_HASH_TAG_BITS`, and architecture-specific SSE2 / NEON mask generation.
- Macro-generated dispatchers (`GEN_ZSTD_*_SEARCH_FN`, `ZSTD_searchMax`) specialize on `dictMode`, `mls`, and `rowLog` to avoid indirect calls in hot paths.

Dependencies/integration:
- Deeply coupled to `ZSTD_MatchState_t`, window/dictionary bookkeeping, repcode encoding (`OFFSET_TO_OFFBASE`, `REPCODE1_TO_OFFBASE`), and sequence output via `ZSTD_storeSeq()`.
- Uses `ZSTD_count()`, `ZSTD_count_2segments()`, `MEM_read32()`, prefetch macros, and architecture intrinsics from common internals.
- Exported block compressors are the strategy entry points used elsewhere by compressor selection.

Risks:
- Heavy reliance on pointer arithmetic and “safe if caller respected bounds” assertions (`ip <= iend-8`, `match+4 <= dictEnd`, etc.); misuse can corrupt trees or read out of bounds.
- Dictionary/extDict/dictMatchState branches are easy to regress because the same algorithm has subtly different base pointers and validity windows.
- Lazy-skipping and `nextToUpdate` skipping are performance heuristics that intentionally sacrifice some ratio; bugs here can silently reduce compression or miss matches.
- Macro specialization and ISA-specific paths complicate debugging and code size.

Study notes:
- Read this as two layers: match-finder maintenance/search first, parse loop second.
- `offBase` is not always a raw offset; it may encode repcodes, so follow `OFFBASE_*` helpers carefully.
- The file exposes a clear strategy matrix: greedy/lazy/lazy2/btlazy2 × noDict/extDict/dictMatchState/dedicatedDictSearch × optional row-hash.

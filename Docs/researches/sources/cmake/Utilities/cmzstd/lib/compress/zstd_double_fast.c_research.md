# Research: sources/cmake/Utilities/cmzstd/lib/compress/zstd_double_fast.c

## Purpose
This file implements zstd’s “double fast” block compressors. The strategy maintains both a long-match hash table and a short-match table to find matches quickly while still probing for better long matches, including no-dictionary, attached-dictionary, and external-dictionary modes.

## Important APIs/Data Structures
- Table-fill routines: `ZSTD_fillDoubleHashTableForCDict()`, `ZSTD_fillDoubleHashTableForCCtx()`, and public wrapper `ZSTD_fillDoubleHashTable()`.
- Main compressors: `ZSTD_compressBlock_doubleFast_noDict_generic()`, `ZSTD_compressBlock_doubleFast_dictMatchState_generic()`, `ZSTD_compressBlock_doubleFast_extDict_generic()`.
- Public dispatchers: `ZSTD_compressBlock_doubleFast()`, `ZSTD_compressBlock_doubleFast_dictMatchState()`, `ZSTD_compressBlock_doubleFast_extDict()`.
- Uses `ZSTD_MatchState_t` for window/hash tables and `SeqStore_t` for sequence emission.
- Macro-generated specializations (`ZSTD_GEN_DFAST_FN`) produce min-match variants for 4/5/6/7-byte minimum matches.

## Control Flow
- Table-fill functions preseed hash tables from dictionary or context windows, inserting every third position and opportunistically filling skipped slots when entries are empty.
- The no-dictionary generic compressor loops over the source while tracking two hash spaces:
  - probe repcode at `ip+1`;
  - check long match at current position;
  - if a short match exists, probe for an even better long match at `ip+1`;
  - emit the best match, then perform complementary insertions and immediate-repcode chaining.
- The dictionary-match-state variant runs similar logic, but each search position compares both prefix candidates and attached-dictionary candidates via tagged dictionary hash tables, with optional prefetching of cdict tables.
- The ext-dict variant treats prefix and external dictionary memory as two segments of one searchable space and uses `ZSTD_count_2segments()` to continue matches across the dictionary/prefix boundary.
- Public wrappers dispatch strictly by `minMatch`.

## Dependencies
- Includes `zstd_compress_internal.h` and its own header.
- Depends on hash helpers, match counters, sequence storage, repcode macros, window-bound calculations, dictionary tag packing/comparison helpers, and common debug/error macros.
- Optionally compiles out entirely under `ZSTD_EXCLUDE_DFAST_BLOCK_COMPRESSOR`.

## Integration Points
- Selected through `ZSTD_selectBlockCompressor()` for strategies that use the double-fast matchfinder.
- Consumes and mutates `ms->hashTable`, `ms->chainTable`, window limits, dictionary attachments, and `rep[]` history supplied by the surrounding block compressor.
- Emits sequences into the shared `SeqStore_t`, which later feeds the literals/sequence entropy encoders.

## Risks
- The implementation is performance-tuned and branch-sensitive. Small structural refactors can degrade instruction scheduling or branch predictability even if correctness remains intact.
- It uses pointer-overflow-tolerant attributes and extensive manual bounds logic. Window-limit bugs can become out-of-range reads.
- Repcode invalidation/restoration at block start/end is subtle, especially when prior repcodes fall outside the current prefix or dictionary reach.
- Dictionary-match-state mode depends on tagged-hash correctness and index-delta math between dictionary and prefix address spaces.
- The compressor intentionally skips some candidate positions for speed; behavior changes here alter both compression ratio and runtime in ways that are hard to reason about from unit tests alone.

## Test/Build Signals
- Assertions cover dictionary range assumptions, repcode expectations, and state relationships.
- `ZSTD_EXCLUDE_DFAST_BLOCK_COMPRESSOR` provides a build-time feature gate.
- The file contains architecture-specific prefetch behavior and relies on performance-sensitive heuristics, so regression testing should include perf/corpus comparisons, not just correctness.

# Research: sources/cmake/Utilities/cmzstd/lib/compress/zstd_fast.c

## Purpose
This file implements zstd’s “fast” block compressors, the lower-overhead matchfinder family optimized for speed over compression ratio. It provides hash-table fill helpers and three search variants: no dictionary, attached dictionary (`dictMatchState`), and external dictionary (`extDict`).

## Important APIs/Data Structures
- Hash preload functions: `ZSTD_fillHashTableForCDict()`, `ZSTD_fillHashTableForCCtx()`, and `ZSTD_fillHashTable()`.
- Match test helpers: `ZSTD_match4Found_cmov()` and `ZSTD_match4Found_branch()`, which differ only in how they avoid/embrace branches on range checks.
- Main compressors: `ZSTD_compressBlock_fast_noDict_generic()`, `ZSTD_compressBlock_fast_dictMatchState_generic()`, and `ZSTD_compressBlock_fast_extDict_generic()`.
- Public wrappers: `ZSTD_compressBlock_fast()`, `ZSTD_compressBlock_fast_dictMatchState()`, `ZSTD_compressBlock_fast_extDict()`.
- Macro-generated variants (`ZSTD_GEN_FAST_FN`) specialize by min-match and by cmov-vs-branch behavior.

## Control Flow
- Hash preload code inserts one out of every three positions and optionally fills intermediate empty slots depending on whether the target is a cdict or live context.
- The no-dictionary compressor uses a pipelined search pattern across adjacent positions:
  - hash/lookup one position while comparing earlier candidates;
  - probe repcode at `ip2`;
  - test direct hash match with either cmov-based or branch-based range validation;
  - emit a match, then resume with complementary insertions and immediate repcode chaining.
- Public `ZSTD_compressBlock_fast()` chooses the cmov-based or branch-based specialization based on `windowLog`, then dispatches by `minMatch`.
- The `dictMatchState` variant extends the search to a dedicated dictionary match state, comparing tagged dictionary candidates alongside prefix matches and repcodes. Optional cdict prefetching reduces latency.
- The `extDict` variant searches a combined two-segment space spanning external dictionary and current prefix, reverting to the no-dictionary variant when the dictionary is outside max distance.

## Dependencies
- Includes `zstd_compress_internal.h` and `zstd_fast.h`.
- Relies on shared window helpers, hashing, sequence storage, repcode macros, `ZSTD_count()` / `ZSTD_count_2segments()`, tagged-index helpers, prefetch macros, and common memory utilities.

## Integration Points
- One of the core block compressor families selected by strategy dispatch.
- Reads and writes `ZSTD_MatchState_t` hash tables and repcode history, and emits into `SeqStore_t`.
- Its output feeds the later literal and sequence entropy encoding stages.
- Dictionary-preload functions are used when constructing cdict or resetting live compression context tables.

## Risks
- The pipelined no-dictionary loop is deliberately structured around latency hiding. It is difficult to modify safely without harming throughput.
- The ext-dict and dict-match-state variants both combine multiple address spaces; index translation bugs can produce incorrect matches or invalid reads.
- Repcode restoration when offsets start outside the valid window is subtle and duplicated across variants.
- There are several deliberate “don’t search the last few positions” exits for speed. Naively “fixing” those may regress performance more than they help compression.
- `assert(dtlm == ...)` in preload paths documents assumptions about current callers; changing call patterns elsewhere would require revisiting those functions.

## Test/Build Signals
- Assertions guard many invariants, including dictionary alignment assumptions and repcode reach.
- The file contains architecture/predictability-specific choices (`cmov` vs branch, prefetches), so performance regression testing matters alongside correctness.
- Macro-generated variants for multiple `minMatch` values mean build coverage should ensure all cases compile and remain reachable through strategy selection.

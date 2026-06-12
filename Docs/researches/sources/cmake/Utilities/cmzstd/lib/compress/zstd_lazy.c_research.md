# Research: sources/cmake/Utilities/cmzstd/lib/compress/zstd_lazy.c

## Purpose
Implements the greedy, lazy, lazy2, and btlazy2 block compressors for Zstandard in this vendored `cmzstd` copy. The file owns the core match-finder backends used by those strategies: hash chain, binary tree, row-hash/SIMD row match finding, dictionary-match-state lookup, and dedicated-dictionary-search lookup.

## Important APIs/Data Structures
- `ZSTD_compressBlock_lazy_generic()` is the main parser for no-dictionary, dict-match-state, and dedicated-dictionary-search modes.
- `ZSTD_compressBlock_lazy_extDict_generic()` is the ext-dictionary variant with two-segment match counting and ext-dict repcode validation.
- `ZSTD_searchMax()` dispatches to specialized search implementations based on search method, dictionary mode, minimum match length, and row-log.
- `ZSTD_HcFindBestMatch()`, `ZSTD_BtFindBestMatch()`, and `ZSTD_RowFindBestMatch()` implement hash-chain, binary-tree, and row-hash longest-match search.
- `ZSTD_updateDUBT()`, `ZSTD_insertDUBT1()`, and `ZSTD_DUBT_findBestMatch()` maintain and query the double-update binary tree used by the binary-tree search path.
- `ZSTD_dedicatedDictSearch_lazy_loadDictionary()` and `ZSTD_dedicatedDictSearch_lazy_search()` build and query the dedicated dictionary search structure.
- `ZSTD_insertAndFindFirstIndex_internal()` and `ZSTD_row_update_internal()` advance match-state tables up to the current input position.
- Key state flows through `ZSTD_MatchState_t`, especially `hashTable`, `chainTable`, `tagTable`, `hashCache`, `nextToUpdate`, `window`, `dictMatchState`, `hashSalt`, and `lazySkipping`.

## Control Flow
- Compressor entry points such as `ZSTD_compressBlock_greedy()`, `ZSTD_compressBlock_lazy()`, `ZSTD_compressBlock_lazy2()`, and `ZSTD_compressBlock_btlazy2()` are thin wrappers that pick search method and lazy depth.
- The generic loop scans from `ip` to `ilimit`, first checking repcodes, then calling `ZSTD_searchMax()` to find the best regular match.
- If no acceptable match is found, it advances by a skip step based on incompressible distance from `anchor`; after enough skipping it enables `ms->lazySkipping`, reducing table maintenance cost.
- For lazy and lazy2 modes, the parser probes one or two lookahead positions and replaces the current match when a later candidate offers better gain after offset-cost heuristics.
- Once a match is chosen, the code rewinds `start` backward to extend the match, stores a sequence with `ZSTD_storeSeq()`, updates repcodes, and optionally chains immediate repcode-only sequences.
- Search backends update their internal tables before querying. Hash-chain mode links positions in `chainTable`; binary-tree mode incrementally sorts unsorted candidates; row mode rotates through tagged rows and uses SIMD/SWAR masks to shortlist likely collisions before full byte comparison.
- Dictionary-capable paths branch between current prefix, external dictionary, dictionary match state, and dedicated dictionary search, selecting `ZSTD_count()` or `ZSTD_count_2segments()` as needed.

## Dependencies
- Direct includes: `zstd_compress_internal.h`, `zstd_lazy.h`, and `../common/bits.h`.
- Relies on common primitives and macros declared elsewhere: `ZSTD_hashPtr`, `ZSTD_hashPtrSalted`, `ZSTD_count`, `ZSTD_count_2segments`, `ZSTD_storeSeq`, `ZSTD_getLowestMatchIndex`, `ZSTD_getLowestPrefixIndex`, repcode conversion macros, prefetch macros, and architecture-specific SIMD intrinsics.
- Header coupling is strong with `zstd_lazy.h`, which publishes the public block-compressor entry points and helper declarations used by other compression components.

## Integration Points
- Exported entry points are selected by higher-level compressor orchestration through function-pointer tables/macros in headers.
- `ZSTD_row_update()` and `ZSTD_insertAndFindFirstIndex()` are helper APIs used outside this file when dictionaries or tables are preloaded.
- Dedicated dictionary search integrates with an external `dictMatchState` carried inside `ZSTD_MatchState_t`.
- The binary-tree and row-hash implementations share the same `ZSTD_MatchState_t`, so table layout and initialization elsewhere must match the strategy selected here.

## Risks
- Correctness depends on many boundary-sensitive assumptions such as `ip <= iend - 8`, valid `dictLimit` segmentation, and consistent `nextToUpdate`; violating them can corrupt tables or trigger invalid reads.
- `lazySkipping` deliberately trades ratio for speed by not indexing every byte in long incompressible regions.
- Dedicated-dictionary-search repacks hash/chain storage into specialized layouts; mismatched sizing or dictionary-state setup would be hard to diagnose.
- The row-hash path is architecture-sensitive and mixes SIMD and SWAR implementations, so endian and alignment assumptions are important.

## Test/Build Signals
- Almost all code is gated by build macros such as `ZSTD_EXCLUDE_GREEDY_BLOCK_COMPRESSOR`, `ZSTD_EXCLUDE_LAZY_BLOCK_COMPRESSOR`, `ZSTD_EXCLUDE_LAZY2_BLOCK_COMPRESSOR`, and `ZSTD_EXCLUDE_BTLAZY2_BLOCK_COMPRESSOR`; build coverage depends on strategy configuration.
- Extensive `assert()` and `DEBUGLOG()` usage indicates expected validation under debug builds.
- Multiple templated/specialized code-generation macros (`GEN_ZSTD_*`) mean compilation itself is a signal that all `(dictMode, mls, rowLog)` combinations remain type-correct.

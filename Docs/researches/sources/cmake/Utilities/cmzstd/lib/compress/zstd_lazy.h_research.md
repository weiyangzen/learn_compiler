# Research: sources/cmake/Utilities/cmzstd/lib/compress/zstd_lazy.h

## Purpose
Declares the public surface for the lazy-family block compressors and a small set of helper routines used to preload or maintain lazy match-finder state.

## Important APIs/Data Structures
- Compile-time constants:
  `ZSTD_LAZY_DDSS_BUCKET_LOG` defines the bucket fanout for dedicated dictionary search.
  `ZSTD_ROW_HASH_TAG_BITS` defines per-entry row-hash tag width.
- Helper declarations:
  `ZSTD_insertAndFindFirstIndex()`, `ZSTD_row_update()`, `ZSTD_dedicatedDictSearch_lazy_loadDictionary()`, and `ZSTD_preserveUnsortedMark()`.
- Block-compressor entry points for all lazy-family variants:
  greedy, lazy, lazy2, btlazy2, plus `_row`, `_extDict`, `_dictMatchState`, and `_dedicatedDictSearch` forms.
- Macro aliases such as `ZSTD_COMPRESSBLOCK_GREEDY` and `ZSTD_COMPRESSBLOCK_LAZY2_ROW` normalize entry-point selection and collapse to `NULL` when a strategy is compiled out.

## Control Flow
- The header itself has no runtime logic; its control role is compile-time selection.
- Feature macros decide whether each family of function prototypes is exposed as real functions or replaced with `NULL` aliases.
- Upstream callers can choose a compressor through the `ZSTD_COMPRESSBLOCK_*` macros without needing repeated `#ifdef` logic.

## Dependencies
- Includes `zstd_compress_internal.h` for `ZSTD_MatchState_t`, `SeqStore_t`, `U32`, and `ZSTD_REP_NUM`.
- Is paired directly with `zstd_lazy.c`, which provides every declared symbol when the corresponding build flag enables it.

## Integration Points
- Higher-level compression selection code can include this header to bind lazy-family block compressors into strategy tables.
- Dictionary/table-loading code can call the helper declarations to keep match-state structures synchronized with the lazy search implementations.
- The `NULL` alias pattern lets other modules probe availability without extra preprocessor branching.

## Risks
- The header exposes many mutually exclusive build surfaces; mismatches between compile flags and caller expectations can silently remove strategies through `NULL` aliases.
- `ZSTD_LAZY_DDSS_BUCKET_LOG` and row-hash constants are part of layout assumptions shared with `zstd_lazy.c`; changing them independently would break table packing.

## Test/Build Signals
- Successful builds across different exclusion-flag combinations are the main signal for this file.
- Because disabled variants map to `NULL`, any call sites that do not guard strategy availability should fail quickly in integration testing.

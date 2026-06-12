# Research: sources/cmake/Utilities/cmzstd/lib/compress/zstd_double_fast.h

## Purpose
This header declares the internal double-fast matchfinder/block-compressor interface and maps it to macro names used elsewhere in the compressor.

## Important APIs/Data Structures
- `ZSTD_fillDoubleHashTable()` preloads double-fast hash tables.
- `ZSTD_compressBlock_doubleFast()`, `ZSTD_compressBlock_doubleFast_dictMatchState()`, and `ZSTD_compressBlock_doubleFast_extDict()` are the three runtime variants.
- Macro aliases `ZSTD_COMPRESSBLOCK_DOUBLEFAST`, `ZSTD_COMPRESSBLOCK_DOUBLEFAST_DICTMATCHSTATE`, and `ZSTD_COMPRESSBLOCK_DOUBLEFAST_EXTDICT` expose function pointers or `NULL` depending on build configuration.

## Control Flow
The header itself contains only declarations and macro selection logic. The significant flow is conditional compilation:
- when `ZSTD_EXCLUDE_DFAST_BLOCK_COMPRESSOR` is not defined, real functions are declared and macros alias them;
- otherwise, the macros resolve to `NULL`, allowing higher-level selection code to compile without the implementation.

## Dependencies
- Includes `../common/mem.h` for base integer types and `zstd_compress_internal.h` for core compression state types.

## Integration Points
- Consumed by block-compressor selection code and any source file that needs to reference double-fast implementations through macros or direct declarations.
- The `NULL` macro fallback is part of the integration contract for builds that remove this compressor.

## Risks
- Macro indirection means callers may treat these as function pointers; build configurations that exclude the implementation must correctly guard against `NULL` use.
- Because the declarations depend on internal types, any structural churn in `ZSTD_MatchState_t` or `SeqStore_t` propagates here.

## Test/Build Signals
- The main signal is compile/link behavior across both normal and `ZSTD_EXCLUDE_DFAST_BLOCK_COMPRESSOR` builds.
- Correctness is validated indirectly through the `.c` implementation and strategy dispatch.

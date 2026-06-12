# Research: sources/cmake/Utilities/cmzstd/lib/compress/zstd_fast.h

## Purpose
This header declares the internal fast-matchfinder block compressor interface used by the zstd compression engine.

## Important APIs/Data Structures
- `ZSTD_fillHashTable()` preloads the fast hash table for either a live context or a cdict.
- `ZSTD_compressBlock_fast()`, `ZSTD_compressBlock_fast_dictMatchState()`, and `ZSTD_compressBlock_fast_extDict()` are the three exposed fast-compressor variants.
- The APIs depend on `ZSTD_MatchState_t`, `SeqStore_t`, and repcode arrays declared in compression internals.

## Control Flow
The header contains declarations only. It defines the available control-flow branches for higher-level dispatch:
- standard fast compression without dictionary attachment;
- fast compression against an attached dictionary match state;
- fast compression against an external dictionary view.

## Dependencies
- Includes `../common/mem.h` and `zstd_compress_internal.h`.
- Depends transitively on the internal compression-state model and helper macros from the shared internal header.

## Integration Points
- Used by strategy-selection code and any compression implementation that needs to invoke the fast block compressor directly.
- Serves as the build-time contract between `zstd_fast.c` and the rest of `lib/compress`.

## Risks
- The API is internal and tightly coupled to the exact shape of `ZSTD_MatchState_t`; refactors in the internal header will ripple here.
- Callers must select the correct variant for dictionary mode. The type system does not prevent using the wrong entry point with an incompatible match-state configuration.

## Test/Build Signals
- Compile and link validation across all call sites is the main direct signal.
- Runtime validation occurs through the behavior of the implementation variants in `zstd_fast.c`.

# Research: sources/cmake/Utilities/cmzstd/lib/deprecated/zbuff_decompress.c

## Purpose
This file implements the deprecated buffered decompression API by forwarding `ZBUFF_*` decompression calls to the current `ZSTD_DStream` API. It exists to keep legacy callers working without maintaining a separate decompression engine.

## Important APIs/data structures
- Context lifecycle:
  - `ZBUFF_createDCtx()`
  - `ZBUFF_createDCtx_advanced()`
  - `ZBUFF_freeDCtx()`
- Initialization:
  - `ZBUFF_decompressInit()`
  - `ZBUFF_decompressInitDictionary()`
- Streaming:
  - `ZBUFF_decompressContinue()`
- Size hints:
  - `ZBUFF_recommendedDInSize()`
  - `ZBUFF_recommendedDOutSize()`
- `ZBUFF_DCtx` is an alias of `ZSTD_DStream`.

## Control flow
- Creation/free functions are direct wrappers around `ZSTD_createDStream*()` and `ZSTD_freeDStream()`.
- `ZBUFF_decompressInitDictionary()` forwards to `ZSTD_initDStream_usingDict()`.
- `ZBUFF_decompressInit()` forwards to `ZSTD_initDStream()`.
- `ZBUFF_decompressContinue()` converts caller buffers and size pointers into `ZSTD_outBuffer` and `ZSTD_inBuffer`, calls `ZSTD_decompressStream()`, then copies produced/consumed byte counts back to the pointer arguments.
- Recommended-size helpers expose the modern stream decoder’s preferred I/O sizing.

## Dependencies
- `../zstd.h` for the modern stream decoder API and the temporary deprecation-warning suppression macro.
- `zbuff.h` for deprecated type aliases and declarations.

## Integration points
- This is the decompression counterpart to `zbuff_compress.c`; together they implement the full deprecated buffered streaming API.
- It depends on the entire modern decompression stack in `zstd_decompress.c` through `ZSTD_decompressStream()`, so all correctness, dictionary handling, and state management live below this wrapper.
- Recommended buffer sizes are inherited from `ZSTD_DStreamInSize()` and `ZSTD_DStreamOutSize()`.

## Risks
- The wrapper is thin, but it preserves legacy calling semantics where input/output lengths are passed by pointer and updated in place. Any mismatch in this translation would break older callers immediately.
- It explicitly suppresses deprecation warnings around `ZSTD_initDStream_usingDict`, indicating the compatibility layer already sits on older modern APIs in at least one place.
- Since behavior is fully delegated, downstream code may attribute decompression-stream errors to `ZBUFF` even though root causes live in the modern decoder stack.

## Test/build signals
- Link and API-compatibility tests are the main signal here: create/init/decompress/free flows should match direct `ZSTD_DStream` usage after buffer-struct translation.
- The warning-suppression define indicates builds with stricter deprecation settings should still compile this compatibility layer cleanly.

# Research: sources/cmake/Utilities/cmzstd/lib/deprecated/zbuff_compress.c

## Purpose
This file implements the deprecated buffered compression API by forwarding `ZBUFF_*` calls to the modern `ZSTD_CStream` API. It preserves older symbol names and argument conventions while delegating all real compression behavior to the current stream compressor.

## Important APIs/data structures
- Context lifecycle:
  - `ZBUFF_createCCtx()`
  - `ZBUFF_createCCtx_advanced()`
  - `ZBUFF_freeCCtx()`
- Initialization:
  - `ZBUFF_compressInit()`
  - `ZBUFF_compressInitDictionary()`
  - `ZBUFF_compressInit_advanced()`
- Streaming operations:
  - `ZBUFF_compressContinue()`
  - `ZBUFF_compressFlush()`
  - `ZBUFF_compressEnd()`
- Size hints:
  - `ZBUFF_recommendedCInSize()`
  - `ZBUFF_recommendedCOutSize()`
- The effective state object is `ZBUFF_CCtx`, an alias of `ZSTD_CStream`.

## Control flow
- Context creation/free functions are direct wrappers over `ZSTD_createCStream*()` and `ZSTD_freeCStream()`.
- `ZBUFF_compressInit_advanced()` is the main compatibility path for old advanced initialization. It:
  - preserves the historical “0 pledged size means unknown” behavior,
  - resets the stream session,
  - sets pledged size,
  - validates and applies individual compression parameters,
  - loads a dictionary.
- `ZBUFF_compressInitDictionary()` resets the session, sets compression level, and loads a dictionary.
- `ZBUFF_compressInit()` simply calls `ZSTD_initCStream()`.
- The streaming functions adapt old pointer-based size in/out conventions into `ZSTD_outBuffer` / `ZSTD_inBuffer` structs, call the corresponding modern stream function, then write back consumed/produced counts through the caller’s pointers.

## Dependencies
- `zbuff.h` with `ZBUFF_STATIC_LINKING_ONLY` enabled for advanced declarations.
- `../common/error_private.h` for the `FORWARD_IF_ERROR` macro path.
- Modern compressor APIs and types from `../zstd.h` transitively through `zbuff.h`.

## Integration points
- Forms the compression half of the deprecated compatibility layer paired with `zbuff_decompress.c`.
- Relies entirely on the modern zstd stream compressor for actual buffering, frame formatting, and dictionary handling.
- Exposes recommended input/output sizes by forwarding to `ZSTD_CStreamInSize()` and `ZSTD_CStreamOutSize()`, so legacy callers follow modern buffer heuristics automatically.

## Risks
- Compatibility behavior matters more than local algorithmic correctness. In particular, the pledged-size compatibility tweak in `ZBUFF_compressInit_advanced()` is easy to break if the wrapper is “simplified.”
- The wrapper maps old APIs onto newer parameter names; if underlying parameter semantics change, legacy callers may observe behavior shifts without any change in this file.
- Dictionary data lifetime follows the modern `ZSTD_CCtx_loadDictionary()` semantics, which older users may not re-check.

## Test/build signals
- The file depends on deprecated/static-linking-only declarations, so builds that disable those paths would expose integration breakage quickly.
- Regression tests should focus on symbol compatibility and behavioral equivalence versus calling the underlying `ZSTD_*` stream functions directly with translated buffers and parameters.

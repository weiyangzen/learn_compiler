# Research: sources/cmake/Utilities/cmzstd/lib/deprecated/zbuff.h

## Purpose
This header preserves the older buffered streaming API layer (`ZBUFF_*`) on top of the modern `ZSTD_*Stream` APIs. It exists as a deprecated compatibility surface for callers that still expect the historical names and calling conventions.

## Important APIs/data structures
- Type aliases:
  - `ZBUFF_CCtx` -> `ZSTD_CStream`
  - `ZBUFF_DCtx` -> `ZSTD_DStream`
- Deprecated compression APIs:
  - `ZBUFF_createCCtx`, `ZBUFF_freeCCtx`
  - `ZBUFF_compressInit`, `ZBUFF_compressInitDictionary`, `ZBUFF_compressInit_advanced`
  - `ZBUFF_compressContinue`, `ZBUFF_compressFlush`, `ZBUFF_compressEnd`
- Deprecated decompression APIs:
  - `ZBUFF_createDCtx`, `ZBUFF_freeDCtx`
  - `ZBUFF_decompressInit`, `ZBUFF_decompressInitDictionary`, `ZBUFF_decompressContinue`
- Error and sizing helpers:
  - `ZBUFF_isError`, `ZBUFF_getErrorName`
  - recommended buffer-size functions for compression and decompression
- `ZBUFF_DEPRECATED(message)` macro family:
  compiler-specific annotation wrapper controlling deprecation diagnostics.

## Control flow
- The header itself is declarative. It documents the intended buffered streaming workflow:
  - create context,
  - initialize with or without dictionary,
  - repeatedly provide arbitrary-sized input/output buffers,
  - flush or end compression,
  - loop decompression until the return code indicates complete frame flush.
- Static-linking-only declarations extend the base API with custom allocators and advanced initialization but still funnel to the same underlying stream machinery.

## Dependencies
- Standard `stddef.h` for `size_t`.
- `../zstd.h` for modern stream types, parameter types, and exported API attributes.

## Integration points
- Implemented by `zbuff_common.c`, `zbuff_compress.c`, and `zbuff_decompress.c`.
- Acts as a compatibility shim for external codebases that have not migrated to `ZSTD_compressStream()` / `ZSTD_decompressStream()`.
- The static-linking-only section relies on `ZSTD_STATIC_LINKING_ONLY` definitions from `zstd.h`, exposing more advanced parameter and allocator types.

## Risks
- The API is explicitly deprecated; new code should not take fresh dependencies on it.
- Because it aliases directly onto modern stream contexts, lifetime and thread-safety rules are inherited from `ZSTD_CStream`/`ZSTD_DStream`, but older callers may assume different semantics.
- Deprecation-warning suppression is compiler-specific, so portability depends on `ZBUFF_DEPRECATED` being correctly mapped for the active toolchain.
- The advanced section is marked experimental and unsuitable for dynamic-library coupling, which is an ABI risk if downstream users ignore the note.

## Test/build signals
- The header is dominated by deprecation messaging and migration notes rather than new functionality, indicating maintenance emphasis is compatibility rather than feature growth.
- Conditional sections for `ZBUFF_DISABLE_DEPRECATE_WARNINGS` and `ZBUFF_STATIC_LINKING_ONLY` suggest build coverage should include both warning-enabled and static-linking configurations.

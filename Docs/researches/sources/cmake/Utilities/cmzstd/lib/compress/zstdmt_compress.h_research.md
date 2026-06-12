# Research: sources/cmake/Utilities/cmzstd/lib/compress/zstdmt_compress.h

## Purpose

This header declares the internal multi-threaded compression interface used by zstd's main compressor implementation. It does not implement compression itself; instead it defines the internal contract for creating a multi-threaded compression context, initializing a frame, feeding streaming input, querying progress, and releasing resources.

## Important APIs/Data Structures

- `ZSTDMT_CCtx` is forward-declared here as the opaque multi-threaded compression context type.
- `ZSTDMT_createCCtx_advanced(unsigned nbWorkers, ZSTD_customMem cMem, ZSTD_threadPool* pool)` constructs a multi-threaded compression context, optionally bound to a caller-supplied thread pool.
- `ZSTDMT_freeCCtx()` and `ZSTDMT_sizeof_CCtx()` provide lifecycle and memory-footprint hooks.
- `ZSTDMT_initCStream_internal()` initializes a streaming frame with raw dictionary bytes or a prepared `ZSTD_CDict`, `ZSTD_CCtx_params`, and an optional pledged source size.
- `ZSTDMT_compressStream_generic()` is the central streaming entry point. It accepts `ZSTD_inBuffer`, `ZSTD_outBuffer`, and a `ZSTD_EndDirective` to cover continue, flush, and end semantics through one internal call.
- `ZSTDMT_nextInputSizeHint()`, `ZSTDMT_toFlushNow()`, `ZSTDMT_updateCParams_whileCompressing()`, and `ZSTDMT_getFrameProgression()` expose state needed by higher-level stream orchestration.
- Constants declared here shape caller expectations: `ZSTDMT_NBWORKERS_MAX`, `ZSTDMT_JOBSIZE_MIN`, `ZSTDMT_JOBLOG_MAX`, and `ZSTDMT_JOBSIZE_MAX`.

## Control Flow

- Callers create a `ZSTDMT_CCtx` once, typically reusing it across frames.
- For each frame, callers invoke `ZSTDMT_initCStream_internal()` with validated parameters and either a raw dictionary, prepared `ZSTD_CDict`, or neither.
- Streaming then proceeds through repeated `ZSTDMT_compressStream_generic()` calls. The caller supplies input and output buffers plus the current end directive.
- During streaming, callers may query `ZSTDMT_nextInputSizeHint()` to size future input, `ZSTDMT_toFlushNow()` to see whether produced output is immediately available, `ZSTDMT_getFrameProgression()` to report progress, and `ZSTDMT_updateCParams_whileCompressing()` to apply the limited set of parameter changes allowed mid-frame.
- Once the context is no longer needed, callers release it with `ZSTDMT_freeCCtx()`.

## Dependencies

- `zstd_deps.h` provides basic shared types such as `size_t`.
- The header defines `ZSTD_STATIC_LINKING_ONLY` before including `zstd.h`, because it needs internal-only zstd types such as `ZSTD_CCtx_params`, `ZSTD_EndDirective`, `ZSTD_frameProgression`, `ZSTD_customMem`, and buffer structs.
- The declarations assume the existence of `ZSTD_threadPool`, `ZSTD_CDict`, and `ZSTD_DictContentType_e` definitions from the vendored zstd codebase.

## Integration Points

- The comments explicitly say this is a private interface for `ZSTD_compress.c`, not a stable public API for external consumers.
- Older external entry points for multi-threading have been superseded by `ZSTD_compress2()` and `ZSTD_compressStream2()`, so this header now acts as an internal bridge layer rather than a public surface.
- The creation API allows integration either with an internally managed worker pool or a shared `ZSTD_threadPool`, which matters for embedding zstd inside larger systems that coordinate thread ownership.
- The note that `ZSTD_MULTITHREAD` must be defined at build time ties this header directly to feature selection in the zstd build configuration.

## Risks

- Because this is an internal header, callers are expected to validate invariants externally. Misuse, especially around dictionary arguments and stream initialization order, is not protected by a stable public compatibility layer.
- The API shape exposes internal parameter structs such as `ZSTD_CCtx_params`, so any drift between this header and the implementation would break compilation or produce subtle behavioral mismatches.
- The comments warn that reused contexts may retain allocations from prior frames even if they are not needed for the next frame, which matters for memory-sensitive integrations.
- The compile-time dependence on `ZSTD_MULTITHREAD` means consumers must not assume these entry points are always functional, even if the header is present.

## Test/Build Signals

- The strongest build signal is the documented requirement that `ZSTD_MULTITHREAD` be enabled; otherwise `ZSTDMT_createCCtx*()` is expected to fail.
- The constants for job count and job sizes make boundary-value tests straightforward: maximum worker count, minimum job size clamping, and 32-bit versus 64-bit build differences.
- The internal-only comment and `ZSTD_STATIC_LINKING_ONLY` usage indicate this header is validated mainly through integration with zstd's internal compressor build rather than standalone unit tests.
- Since the API includes progress and flush-query hooks, streaming integration tests are the relevant behavioral signal for callers using this interface.

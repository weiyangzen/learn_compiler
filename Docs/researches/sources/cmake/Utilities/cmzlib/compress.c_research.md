# Research: sources/cmake/Utilities/cmzlib/compress.c

## Purpose
This file implements the convenience APIs that compress a complete memory buffer in one call and compute a conservative upper bound for the required destination size.

## Important APIs/Data Structures
- `compress2(Bytef *dest, uLongf *destLen, const Bytef *source, uLong sourceLen, int level)`.
- `compress(...)`: wrapper using `Z_DEFAULT_COMPRESSION`.
- `compressBound(uLong sourceLen)`: upper-bound estimator.
- `z_stream stream`: transient streaming state used to drive `deflate`.

## Control Flow
`compress2()` initializes a local `z_stream` with default allocators, calls `deflateInit`, then feeds input and output to `deflate()` in a loop. Because the API accepts `uLong` lengths while the streaming layer uses `uInt` chunk sizes, the function slices both source and destination into `uInt`-sized pieces using `max = (uInt)-1`. It keeps calling `deflate` with `Z_NO_FLUSH` until all input is staged, then finishes with `Z_FINISH`, records `stream.total_out`, and returns `Z_OK` only when the stream ends cleanly.

`compress()` is a thin wrapper, and `compressBound()` uses zlib's documented formula based on fractional overhead plus a small constant.

## Dependencies
- `zlib.h` for the public zlib API and `deflate*` declarations.
- The actual deflate implementation provided by sibling `cmzlib` sources.

## Integration Points
- Exposes the classic one-shot compression entry points expected by zlib callers.
- Internally delegates to the streaming deflate engine, so its behavior must stay aligned with `deflateInit` defaults and stream semantics.

## Risks
- The comment notes that `compressBound()` must change if `deflateInit()` defaults like `memLevel` or `windowBits` change.
- `compress2()` assumes callers provide an adequately sized destination buffer; undersizing surfaces as `Z_BUF_ERROR`.
- Large-buffer correctness relies on the chunking loop preserving total lengths across `uLong` to `uInt` conversions.

## Test/Build Signals
- No file-local tests exist.
- Build signal is successful compilation and linkage with the deflate engine.
- Functional checks should cover successful compression, buffer-too-small handling, invalid compression levels, and consistency between `compressBound()` and real output sizes.

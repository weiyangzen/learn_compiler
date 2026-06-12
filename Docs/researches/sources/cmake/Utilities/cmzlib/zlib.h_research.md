# Research: sources/cmake/Utilities/cmzlib/zlib.h

## Purpose

`zlib.h` is the public API contract for the vendored zlib library. It defines the stream structures, status codes, flush/strategy constants, gzip-header structure, and the full function surface for compression, decompression, gzip file I/O, and checksums.

## Important APIs and Data Structures

The central data structure is `z_stream`, which carries input/output pointers, totals, allocator hooks, opaque internal state, data type, and checksum state. `gz_header` models gzip metadata for read/write header handling. The header exposes allocator function types `alloc_func` and `free_func`, public entry points such as `deflate*`, `inflate*`, `compress*`, `uncompress*`, `gz*`, `adler32*`, and `crc32*`, and status/configuration constants like `Z_OK`, `Z_STREAM_END`, `Z_DATA_ERROR`, `Z_NO_FLUSH`, `Z_FINISH`, `Z_BEST_COMPRESSION`, `Z_FIXED`, and `Z_DEFLATED`.

## Control Flow

Runtime control flow lives in the implementation files, but the header organizes the API in layers. It starts by defining version identifiers and core structures, then declares the basic streaming compression and decompression functions, extended initialization/configuration variants, convenience one-shot helpers, gzip file APIs, checksum utilities, and a final block of compatibility/internal exports such as `deflateInit_`, `inflateResetKeep`, and `inflateCodesUsed`.

## Dependencies

`zlib.h` includes `zconf.h` and inherits its typedefs, export annotations, and offset types. Many declarations also depend on feature macros from `zconf.h`, such as `Z_SOLO`, Windows-specific wide-path support, and large-file offset handling.

## Integration Points

All zlib implementation files compile against this contract, and application code is expected to include only this header rather than `zutil.h`. The convenience wrappers in `uncompr.c`, the internal utilities in `zutil.c`, and deflate/inflate implementations all satisfy or consume declarations here. Within CMake's vendored copy, the symbol names can be mangled through `zconf.h` to avoid collisions with an external system zlib.

## Risks

Because this header defines the public ABI, even small signature, typedef, or constant changes are high-impact. The file also mixes stable public API with legacy compatibility exports, which increases the chance of accidental breakage for downstreams that depend on older behavior. The comments document behavioral expectations, so implementation drift against those expectations can create compatibility bugs even when the code still compiles.

## Test/Build Signals

Strong signals include ABI-compatible builds, successful linking of public callers against vendored zlib, interoperability with standard zlib/gzip streams, and version/feature checks using `zlibVersion()` and `zlibCompileFlags()`. Broad API coverage tests are important here because the surface area spans streaming, one-shot, gzip-file, checksum, and compatibility paths.

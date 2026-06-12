# Research: sources/cmake/Utilities/cmzlib/uncompr.c

## Purpose

`uncompr.c` provides the simple buffer-to-buffer decompression wrappers `uncompress()` and `uncompress2()`. It exposes a small convenience API over the streaming inflate engine for callers that already have complete input and an output buffer.

## Important APIs and Data Structures

The public functions are `uncompress2(Bytef*, uLongf*, const Bytef*, uLong*)` and `uncompress(Bytef*, uLongf*, const Bytef*, uLong)`. Internally they allocate no custom state directly; instead they stack-allocate a `z_stream`, initialize it with null allocators, and rely on `inflateInit()`, `inflate()`, and `inflateEnd()`.

## Control Flow

`uncompress2()` initializes the input/output counters, including a one-byte fallback buffer when the caller passed `*destLen == 0`. It calls `inflateInit()`, then loops calling `inflate(Z_NO_FLUSH)` while replenishing `avail_in` and `avail_out` in `uInt`-sized chunks so large `uLong` lengths still work on narrower platforms. After inflate stops, it updates `*sourceLen` to the amount consumed, updates `*destLen` to `total_out` when applicable, tears down state with `inflateEnd()`, and normalizes some terminal statuses: `Z_STREAM_END` becomes `Z_OK`, `Z_NEED_DICT` becomes `Z_DATA_ERROR`, and certain premature-buffer-end cases are also mapped to `Z_DATA_ERROR`. `uncompress()` is a thin wrapper that forwards to `uncompress2()`.

## Dependencies

The file includes only `zlib.h` with `ZLIB_INTERNAL` defined, and depends on the public inflate API plus status codes like `Z_OK`, `Z_BUF_ERROR`, `Z_DATA_ERROR`, and `Z_STREAM_END`.

## Integration Points

This file is the public convenience layer used by consumers that do not want to manage a `z_stream`. It integrates directly with the core inflate implementation through `inflateInit`/`inflate`/`inflateEnd`, and shares zlib's default allocator behavior by leaving `zalloc` and `zfree` null on entry.

## Risks

The API assumes the caller already knows the full uncompressed size and provides a sufficiently large output buffer. That design keeps the wrapper simple but makes `Z_BUF_ERROR` and truncated-stream handling easy to misuse. The special zero-length-output path is subtle: it exists only to detect whether the stream is actually empty or incomplete.

## Test/Build Signals

Relevant signals are compile success against `zlib.h`, round-trip tests using `compress()`/`uncompress()`, and negative tests for truncated input, dictionary-required streams, zero-sized destination buffers, and very large source/destination lengths that force the chunking logic through repeated `avail_in`/`avail_out` reloads.

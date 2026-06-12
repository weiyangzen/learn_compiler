# Research: sources/gcc/gcc/lto-compress.cc

## Purpose
`lto-compress.cc` implements buffered compression and decompression streams for LTO intermediate language sections. It hides the choice of compression backend from section readers/writers and updates LTO byte statistics and timing counters.

## Important APIs/Data Structures
- `struct lto_compression_stream`: stores a flush callback, opaque pointer, expandable buffer, byte counts, allocation size, and a mode flag indicating compression versus uncompression.
- Public API: `lto_start_compression`, `lto_compress_block`, `lto_end_compression`, `lto_start_uncompression`, `lto_uncompress_block`, `lto_end_uncompression`.
- Internal helpers: `lto_new_compression_stream`, `lto_append_to_compression_stream`, `lto_destroy_compression_stream`.
- Backend-specific helpers: `lto_normalized_zlib_level`, `lto_compression_zlib`, `lto_uncompression_zlib`, plus `lto_normalized_zstd_level`, `lto_compression_zstd`, and `lto_uncompression_zstd` when `HAVE_ZSTD_H` is enabled.
- Statistics/timing integration uses `lto_stats` counters and `timevar_push/pop` for `TV_IPA_LTO_COMPRESS` and `TV_IPA_LTO_DECOMPRESS`.

## Control Flow
Callers create a stream with either `lto_start_compression` or `lto_start_uncompression`, then append arbitrary chunks with `lto_compress_block` or `lto_uncompress_block`. These entry points do not transform data immediately; instead they grow an in-memory buffer via `lto_append_to_compression_stream` so the backend sees one contiguous payload.

Finalization chooses the actual codec. Compression always prefers ZSTD when the compiler was built with it, otherwise zlib. Decompression branches on the stored `lto_compression` enum: if the section says ZSTD but the compiler lacks ZSTD support, `lto_end_uncompression` raises a fatal error. Each backend inflates/deflates into temporary output buffers, forwards produced bytes to the caller-supplied callback, updates statistics, and frees the stream state.

## Dependencies
- GCC LTO support types and globals from `lto-streamer.h`, including the `lto_compression` enum and `lto_stats`.
- System compression libraries: mandatory zlib and optional zstd.
- GCC allocation and diagnostics helpers like `xmalloc`, `xrealloc`, `gcc_assert`, `internal_error`, and `fatal_error`.
- Timing support from `timevar.h`.

## Integration Points
- `lto-section-out.cc` uses the compression API when writing compressed sections.
- `lto-section-in.cc` uses the uncompression API when mapping section payloads back into in-memory buffers.
- Compression level policy is driven by the global flag `flag_lto_compression_level`.
- Error messages here surface directly to end users when a compiler cannot decode the compression format used by an object file.

## Risks
- The implementation buffers the entire section before encoding or decoding it, which simplifies the API but increases peak memory usage for large LTO sections.
- Writer/reader compatibility depends on agreeing about the `lto_compression` enum and build-time backend support; a ZSTD-compressed object is unreadable by a compiler built without ZSTD.
- The zlib decompressor repeatedly reinitializes `inflate` while input remains. That mirrors the file's framing assumptions, so any upstream format change would have to preserve them.

## Test/Build Signals
- Compile-time signal: availability of `<zstd.h>` toggles ZSTD paths.
- Runtime signal: byte counters in `lto_stats` and timing variables show whether compression and decompression executed.
- Failure signals are explicit `internal_error` diagnostics for codec failures and a `fatal_error` for unsupported ZSTD input.

# Research: sources/cmake/Utilities/cmzlib/gzread.c

## Purpose
`gzread.c` implements the gzip convenience read path. It detects whether input is actually gzip-compressed or transparent raw data, manages read/decompression buffers, performs inflate-driven decompression, supports pushback and line-oriented reads, and owns read-side cleanup.

## Important APIs/data structures
- Internal helpers: `gz_load()`, `gz_avail()`, `gz_look()`, `gz_decomp()`, `gz_fetch()`, `gz_skip()`, `gz_read()`.
- Exported APIs: `gzread()`, `gzfread()`, `gzgetc()`, `gzgetc_()`, `gzungetc()`, `gzgets()`, `gzdirect()`, `gzclose_r()`.
- Primary state fields used from `gz_state`:
  - `how` to distinguish `LOOK`, `COPY`, `GZIP`.
  - `direct`, `eof`, `past`.
  - `x.have`, `x.next`, `x.pos` for staged output.
  - `in`, `out`, `size`, `want`.
  - Embedded `strm` for inflate state.

## Control flow
- `gz_look()` lazily allocates buffers and an inflate state on first use, then inspects the first two bytes for gzip magic:
  - gzip magic switches to `GZIP` mode and resets inflate;
  - non-gzip input either becomes transparent `COPY` mode or, if a gzip member had already ended, is treated as trailing garbage and ignored.
- `gz_fetch()` is the high-level fill routine:
  - `LOOK` decides how to process input,
  - `COPY` reads directly into the output buffer,
  - `GZIP` inflates into the output buffer via `gz_decomp()`.
- `gz_decomp()` loops until output is produced or a stream ends, translating inflate errors into gzip-layer errors.
- `gz_read()` realizes deferred seeks, then serves bytes from staged output, fetches more buffered output for small reads, or for large reads bypasses staging by reading directly into the caller buffer in `COPY` mode or inflating directly into it in `GZIP` mode.
- `gz_skip()` advances over uncompressed bytes by consuming staged output or fetching more data.
- `gzungetc()` pushes one byte back by reserving space at the front or end of the output buffer.
- `gzclose_r()` ends the inflate stream if allocated, frees buffers, closes the descriptor, and preserves `Z_BUF_ERROR` as a read-side close result when appropriate.

## Dependencies
- Includes `gzguts.h`.
- Uses `inflateInit2()`, `inflateReset()`, `inflate()`, and `inflateEnd()` from the core inflater.
- Uses low-level `read()` and `close()`.
- Uses `gz_error()` from `gzlib.c` for consistent error handling.

## Integration points
- `gzlib.c` provides the initial `gz_state`, deferred seek requests, and reset/error helpers that this file consumes.
- `inflate.c` provides the decompression engine and gzip header/trailer validation.
- Transparent-mode detection allows callers to use the `gz*` read APIs on plain files without preprocessing.

## Risks
- The gzip-vs-raw detection has a documented ambiguity for partially written gzip headers; it assumes gzip headers arrive in one operation.
- `gzungetc()` has finite pushback capacity bounded by the double-sized output buffer; repeated pushback eventually errors with `Z_DATA_ERROR`.
- `gz_read()` returns `0` both on EOF and on some errors, requiring callers to inspect `state->err` via `gzerror()`.
- Trailing non-gzip bytes after a valid gzip member are silently ignored once the stream has entered gzip mode.
- Large direct reads depend on `inflate()` producing output directly into user buffers, which makes position/error bookkeeping sensitive.

## Test/build signals
- Good coverage includes:
  - gzip member reads,
  - transparent raw reads,
  - mixed cases where a gzip member is followed by garbage,
  - `gzgetc`/`gzungetc`/`gzgets`,
  - deferred seeks and rewind behavior.
- Error signals to validate include unexpected EOF inside gzip data, invalid compressed data, pushback overflow, and oversize request handling.
- `gzdirect()` is a useful observable for header-detection behavior immediately after open.

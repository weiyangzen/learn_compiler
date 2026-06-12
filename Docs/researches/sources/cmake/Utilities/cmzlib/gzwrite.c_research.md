# Research: sources/cmake/Utilities/cmzlib/gzwrite.c

## Purpose
`gzwrite.c` implements the gzip convenience write path. It lazily initializes compression buffers and a gzip-configured deflater, accepts buffered and direct writes, supports formatted output, realizes forward seeks by zero-filling, exposes flush/parameter updates, and owns write-side cleanup.

## Important APIs/data structures
- Internal helpers: `gz_init()`, `gz_comp()`, `gz_zero()`, `gz_write()`.
- Exported APIs: `gzwrite()`, `gzfwrite()`, `gzputc()`, `gzputs()`, `gzvprintf()`, `gzprintf()`, `gzflush()`, `gzsetparams()`, `gzclose_w()`.
- Key `gz_state` fields:
  - `direct`, `level`, `strategy`, `reset`.
  - `in`, `out`, `size`, `want`.
  - `seek`, `skip`.
  - `x.pos`, `err`, and embedded `strm`.

## Control flow
- `gz_init()` allocates the input buffer and, unless `direct` is enabled, the output buffer plus a gzip deflate stream via `deflateInit2(..., MAX_WBITS + 16, ...)`.
- `gz_comp()` is the central sink:
  - lazily initializes on first use,
  - writes raw bytes directly when `state->direct` is set,
  - performs pending `deflateReset()` after a prior `Z_FINISH`,
  - repeatedly calls `deflate()` and writes compressed output to the file descriptor.
- `gz_zero()` realizes forward seek requests by compressing zero-filled bytes into the stream.
- `gz_write()` handles the public write semantics:
  - initializes lazily,
  - consumes deferred seek requests,
  - buffers small writes into `state->in`,
  - compresses large writes directly from the caller buffer.
- `gzputc()` fast-paths a single byte into the existing input buffer when possible.
- `gzvprintf()`/`gzprintf()` use the double-sized input buffer to format text directly into pending compression input and compress the front half if the formatted data crosses the normal buffer boundary.
- `gzflush()` forwards zlib flush modes through `gz_comp()`.
- `gzsetparams()` optionally flushes buffered input with `Z_BLOCK` and then calls `deflateParams()` for subsequent input.
- `gzclose_w()` realizes pending seek zeros, finishes the gzip member with `Z_FINISH`, tears down the deflater and buffers, closes the descriptor, and reports the first observed error code.

## Dependencies
- Includes `gzguts.h`.
- Uses `deflateInit2()`, `deflate()`, `deflateReset()`, `deflateParams()`, and `deflateEnd()` from the core encoder.
- Uses low-level `write()` and `close()`.
- Uses `gz_error()` from `gzlib.c`.

## Integration points
- `gzlib.c` creates the `gz_state`, stores deferred seek requests, and provides common error handling that this file builds on.
- `deflate.c` provides the gzip member generation logic, flush semantics, reset-after-finish behavior, and runtime parameter changes this layer exposes.
- `gzclose.c` dispatches to `gzclose_w()` based on the `mode` established at open time.

## Risks
- Deferred seeks are implemented by emitting zeros, not sparse file holes. Callers expecting filesystem-level sparse behavior will get logical gzip padding instead.
- `gzvprintf()` depends on bounded formatting into the extra half of the input buffer; truncation or platform-specific `vsnprintf` behavior can cause it to return `0`.
- `gzsetparams()` changes compression only for future data and may need to flush buffered input first, which can fail on output errors.
- `gz_comp()` uses `Z_FINISH` plus `deflateReset()` semantics to allow new gzip members after a finished member. That contract depends on core deflate behavior remaining stable.
- Direct mode bypasses compression entirely; mixing expectations around compressed vs transparent output is a caller risk.

## Test/build signals
- Coverage should include:
  - first-write lazy initialization,
  - small buffered writes and large direct-compression writes,
  - `gzputc`, `gzputs`, and formatted output,
  - flush modes and `gzsetparams`,
  - forward seeks creating zero-filled gaps,
  - close behavior after normal writes and after errors.
- Build-time `NO_GZCOMPRESS` removes this path entirely, so packaging/build tests should verify expected symbol availability.

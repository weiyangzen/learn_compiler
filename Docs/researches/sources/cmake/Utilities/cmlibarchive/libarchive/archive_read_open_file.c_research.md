# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_read_open_file.c

## Purpose
This file adapts a caller-supplied `FILE *` into libarchive's generic read pipeline. It installs callback hooks so the read core can consume bytes, skip forward, seek, and release adapter state without owning the underlying stream itself.

## Important APIs/data structures
- `struct read_FILE_data` stores the `FILE *`, an allocated read buffer, nominal file size, block size, and a `can_skip` flag that is enabled only for regular files.
- `archive_read_open_FILE(struct archive *a, FILE *f)` allocates adapter state, probes the descriptor with `la_seek_fstat`, sets binary mode on Windows, wires callbacks with `archive_read_set_*_callback`, and finishes with `archive_read_open1(a)`.
- `FILE_read()` uses `fread()` into the owned buffer and reports I/O errors with `archive_set_error()`.
- `FILE_skip()` performs opportunistic forward skipping with `fseek`/`fseeko`/`_fseeki64` or Android `lseek`, but only when the stream was recognized as a regular file and the skip stays within the known file size.
- `FILE_seek()` exposes absolute/relative seek support to the archive core and guards against integer overflow when converting `int64_t` requests into platform seek types.
- `FILE_close()` frees adapter allocations only; it intentionally does not close the caller-owned `FILE *`.

## Control flow
1. `archive_read_open_FILE()` clears prior errors, allocates `read_FILE_data` plus a default `128 KiB` buffer, and records the supplied stream.
2. If `fileno()` + `la_seek_fstat()` reports a regular file, the function registers the file's device/inode with `archive_read_extract_set_skip_file()` and enables fast skip/seek behavior.
3. The archive core later calls `FILE_read()` repeatedly to fill the pipeline from the adapter buffer.
4. When higher layers request skipping, `FILE_skip()` tries a native seek and falls back to returning `0`, which tells the core to read and discard instead.
5. Direct seek requests route through `FILE_seek()`; failures become `ARCHIVE_FATAL`.
6. Shutdown runs through `FILE_close()`, which releases the temporary buffer and adapter object.

## Dependencies
- Standard I/O and file APIs: `fread`, `ferror`, `fileno`, `fseek` family, optional Android `lseek`, and Windows `setmode`.
- libarchive entry points from `archive.h` and platform stat helpers from `archive_platform_stat.h`.
- Error reporting uses `archive_set_error()` and `archive_clear_error()`.

## Integration points
- The callback set installed here feeds the generic reader engine that lives elsewhere in `archive_read`.
- The skip-file registration ties into extraction safety logic so libarchive can avoid overwriting the archive it is currently reading.
- Platform feature macros decide which seek primitive is exposed, so callers inherit host-specific behavior automatically.

## Risks
- `fileno()` is used cautiously but still assumed available enough to probe the stream; unusual `FILE *` providers may degrade to non-seekable behavior.
- `FILE_skip()` permanently disables fast skipping after one seek failure, which is safe but can hide recoverable transient issues behind slower read-and-discard behavior.
- `FILE_seek()` returns `ARCHIVE_FATAL` on failures that may also represent truncation or corrupted higher-level metadata, so downstream diagnostics depend on this adapter's errno state.
- The adapter never closes the `FILE *`; ownership mismatches in callers can leak or double-close streams.

## Test/build signals
- Build behavior depends on `HAVE__FSEEKI64`, `HAVE_FSEEKO`, `__ANDROID__`, `__CYGWIN__`, and `_WIN32`.
- The comments explicitly call out TODOs around offset-aware read alignment, which signals known performance gaps rather than correctness gaps.
- The implementation is small and deterministic, so useful validation signals are regular-file skip/seek coverage, Windows binary-mode behavior, and non-regular stream fallback to read-and-discard.

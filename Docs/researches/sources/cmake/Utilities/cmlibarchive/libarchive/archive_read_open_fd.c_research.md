# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_read_open_fd.c

## Purpose
This file adapts a plain file descriptor into libarchive’s callback-based reader interface, providing read, skip, seek, and close callbacks plus a buffer for block-oriented reads.

## Important APIs / Data Structures
- `archive_read_open_fd(struct archive *a, int fd, size_t block_size)`: exported helper that installs descriptor-backed callbacks and opens the archive.
- `struct read_fd_data`: holds the file descriptor, block size, stream size, `lseek` capability flag, and read buffer.
- Callback implementations: `file_read()`, `file_skip()`, `file_seek()`, and `file_close()`.

## Control Flow
- `archive_read_open_fd()` stats the descriptor with `la_seek_fstat()`, allocates `struct read_fd_data` plus a read buffer of `block_size`, and records whether the descriptor is a regular file.
- Regular files get `use_lseek = 1`, their size cached, and their device/inode passed to `archive_read_extract_set_skip_file()` so extraction can avoid overwriting the source file.
- On Windows/Cygwin, the descriptor is switched to binary mode.
- The function then installs the read, skip, seek, and close callbacks along with the callback data object, and delegates to `archive_read_open1()`.
- `file_read()` performs blocking `read()` with retry on `EINTR`.
- `file_skip()` uses `lseek()` opportunistically for forward skips, rounding down to block-size multiples and refusing to seek past EOF; on `ESPIPE` it falls back to read-and-discard by returning zero.
- `file_seek()` provides general seeking and distinguishes non-seekable descriptors (`ARCHIVE_FAILED`) from other seek failures (`ARCHIVE_FATAL`).
- `file_close()` frees the allocated buffer and state object but deliberately does not close the caller-owned file descriptor.

## Dependencies
- Depends on `archive.h` and `archive_platform_stat.h`.
- Uses POSIX descriptor primitives `read`, `lseek`, `fstat`, and optionally `setmode`.
- Integrates with the generic callback plumbing in `archive_read.c`.

## Integration Points
- This helper is one of the standard open adapters alongside filename- and callback-based open functions; all of them converge on `archive_read_open1()`.
- The skip-file metadata it sets is later consumed by extraction code to prevent self-overwrite.
- Formats and filters see this source only through the generic reader/filter interfaces, not through descriptor-specific APIs.

## Risks
- `file_close()` does not close `fd`, which is correct for libarchive ownership semantics but easy for callers to misunderstand.
- Skip optimization depends on regular-file detection and current descriptor position; malformed or externally mutated descriptors can produce surprising skip behavior.
- The block-size rounding in `file_skip()` is a performance tradeoff that may skip less than requested and force additional reads.
- Incorrectly large seek/skip requests are treated as errors to avoid `off_t` overflow, so 32-bit and 64-bit builds may differ in edge-case behavior.

## Test / Build Signals
- Good coverage should include regular files, pipes, partial-read interruption via `EINTR`, forward skips, explicit seeks, and non-seekable descriptors.
- The use of `la_seek_fstat()` and archive magic/state checks makes this unit sensitive to platform abstraction correctness and caller ordering.

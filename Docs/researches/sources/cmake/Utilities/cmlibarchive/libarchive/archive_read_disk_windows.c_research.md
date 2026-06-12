# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_read_disk_windows.c

## Purpose
This file implements the Windows `archive_read_disk` backend. It traverses the filesystem with Win32 APIs, converts file metadata into `archive_entry` records, and streams regular-file contents with Windows-specific sparse and overlapped I/O handling.

## Important APIs / Data Structures
- `archive_read_disk_new()`, `archive_read_disk_open()`, `archive_read_disk_open_w()`: construct and start a Windows disk reader.
- `_archive_read_next_header()` / `_archive_read_next_header2()`: return filesystem entries as archive headers.
- `_archive_read_data_block()`: streams file payload through synchronous or overlapped reads.
- `next_entry()`: central header-generation routine.
- Key structures are `struct archive_read_disk`, `struct tree`, `struct tree_entry`, `struct filesystem`, `struct restore_time`, and the overlapped I/O state array `struct la_overlapped ol[MAX_OVERLAPPED]`.

## Control Flow
- Initialization mirrors the POSIX backend but uses Windows-specific defaults and path handling. `archive_read_disk_open()` converts narrow paths to wide strings and dispatches to `_archive_read_disk_open_w()`.
- `next_entry()` drives the internal `tree_next()` walker, handling regular, post-descent, and post-ascent states as well as fatal traversal failures.
- For each entry it:
  - gathers `lstat`-like and `stat`-like metadata through Win32 handle queries,
  - applies path/time/owner matching callbacks,
  - interprets symlink mode `L/P/H`,
  - updates current filesystem metadata,
  - copies base `BY_HANDLE_FILE_INFORMATION` fields into the archive entry,
  - records restorable timestamps,
  - applies supported file attributes as fflags,
  - opens regular files with `CreateFileW`/`CreateFile2` when payload or sparse probing is needed.
- Sparse mapping can be imported from disk for files marked `FILE_ATTRIBUTE_SPARSE_FILE`, then normalized by `setup_sparse()`.
- `_archive_read_next_header2()` closes any prior file handle, clears the reusable entry, loops until `next_entry()` does not return `ARCHIVE_RETRY`, then initializes per-entry payload state and overlapped-read bookkeeping.
- `_archive_read_data_block()` uses a pipeline of overlapped reads when enabled: `start_next_async_read()` queues requests, `GetOverlappedResult()` waits for the oldest in-flight block, and the function returns `(buff, size, offset)` blocks until `entry_remaining_bytes` reaches zero.

## Dependencies
- Depends on Win32 filesystem and handle APIs such as `CreateFileW`, `ReadFile`, `GetOverlappedResult`, `CancelIo`, `FindFirstFile`, `DeviceIoControl`, and reparse-point handling.
- Uses wide-string support from `archive_string.h`, timestamp conversion helpers from `archive_time_private.h`, and private disk-reader state from `archive_read_disk_private.h`.
- Integrates with `archive_match_*` filtering and owner lookup callbacks just like the POSIX backend.

## Integration Points
- This is the Windows counterpart to `archive_read_disk_posix.c` behind the same public `archive_read_disk_*` API surface.
- `archive_read_disk_entry_from_file.c` is not the main metadata path here; this file performs most Windows-specific metadata copying directly inside `next_entry()`.
- Shared owner lookup configuration from `archive_read_disk_set_standard_lookup.c` still feeds `archive_read_disk_uname()` / `gname()` calls here.

## Risks
- The file mixes traversal, metadata, sparse probing, and asynchronous file I/O, so changes can have wide blast radius.
- Overlapped I/O requires careful synchronization of `ol_idx_*`, `ol_num_*`, offsets, and sparse extents; bugs can corrupt returned block ordering.
- Windows reparse points and symlink semantics differ materially from POSIX, making `L/P/H` behavior easy to regress.
- Sector-aligned sparse normalization is mandatory for unbuffered/direct-ish reads; incorrect alignment can make `CreateFile` or `ReadFile` behavior fail.
- Error mapping from Win32 codes into `errno` goes through `la_dosmaperr()`, so diagnostics and return semantics depend on correct translation.

## Test / Build Signals
- The entire file is gated on `_WIN32 && !__CYGWIN__`, so platform-specific build jobs are required to compile it at all.
- Wide-path entry points, sparse-file handling, reparse points, and overlapped I/O are the highest-value regression targets.
- The reader reports state via the same archive state machine as other backends, so existing `archive_read_disk` integration tests can likely be reused with Windows-specific fixtures.

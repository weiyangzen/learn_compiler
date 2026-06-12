# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_read_extract2.c

## Purpose
This file implements the lower-level extraction path that copies the current archive entry from an `archive_read` handle into a caller-supplied `archive_write` destination, typically `archive_write_disk`.

## Important APIs / Data Structures
- `__archive_read_get_extract(struct archive_read *a)`: lazily allocates `struct archive_read_extract` and installs its cleanup hook on the reader.
- `archive_read_extract2(struct archive *, struct archive_entry *, struct archive *ad)`: exported extraction routine using a caller-supplied writer.
- `archive_read_extract_set_progress_callback()`: stores a per-block progress callback in the extract helper state.
- `copy_data(struct archive *ar, struct archive *aw)`: internal loop that transfers sparse-aware data blocks from reader to writer.

## Control Flow
- `__archive_read_get_extract()` allocates the helper object on demand and records `archive_read_extract_cleanup()` into `a->cleanup_archive_extract`.
- `archive_read_extract2()` optionally propagates the “skip this source file” device/inode pair into `archive_write_disk_set_skip_file()` when the reader has one configured.
- It writes the entry header to the destination archive via `archive_write_header(ad, entry)`. If that fails worse than `ARCHIVE_WARN`, it clamps the result up to `ARCHIVE_WARN` and copies the write-side error onto the read archive.
- If the header was accepted and the entry has content, `copy_data()` loops over `archive_read_data_block()` and forwards each `(buff, size, offset)` tuple into `archive_write_data_block()`.
- After payload transfer, `archive_write_finish_entry()` finalizes the destination side. The function then merges header/data/finalization status and preserves the first useful error string.
- `archive_read_extract_set_progress_callback()` simply records a callback invoked after each successfully written data block.

## Dependencies
- Depends on `archive.h`, `archive_entry.h`, `archive_private.h`, and `archive_read_private.h`.
- Uses write-side APIs such as `archive_write_header()`, `archive_write_data_block()`, `archive_write_finish_entry()`, `archive_write_disk_set_skip_file()`, and `archive_write_free()`.
- Consumes sparse-aware block offsets from the generic read API.

## Integration Points
- `archive_read_extract.c` is the convenience wrapper that creates and caches a write-disk target before calling `archive_read_extract2()`.
- The helper cleanup function is invoked from `_archive_read_free()` in `archive_read.c`.
- Any custom `archive_write` implementation can be used here, not just `archive_write_disk`, as long as it supports header, data-block, and finish-entry operations.

## Risks
- Return-code normalization intentionally downgrades some write-side failures to `ARCHIVE_WARN`, so callers need to inspect final status carefully.
- The function assumes the writer can consume sparse-style `archive_write_data_block()` offsets correctly; misbehaving writers can corrupt output layout.
- Progress callbacks run inside the copy loop and can affect performance or reentrancy if they do too much.
- Error propagation copies messages from the writer onto the reader, which is convenient but can obscure where a failure originated when debugging.

## Test / Build Signals
- This file is best validated through integration tests that cover header failure, mid-stream write failure, finish-entry failure, sparse writes, and progress callback invocation.
- The cleanup hook installation is a useful lifecycle signal: freeing the parent reader should reclaim any lazily created extraction helper state.

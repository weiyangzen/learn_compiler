# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_read_data_into_fd.c

## Purpose
This file implements a convenience helper that streams the current archive entry directly into an output file descriptor, preserving sparse layout when possible and minimizing extra copying.

## Important APIs / Data Structures
- `archive_read_data_into_fd(struct archive *a, int fd)`: main exported helper.
- `pad_to(...)`: internal sparse-gap helper that either `lseek`s over a hole on regular files or explicitly writes zero-filled buffers on non-seekable outputs.
- Uses `archive_read_data_block()` as its upstream input source and standard `struct stat` plus descriptor metadata from `fstat()`.

## Control Flow
- `archive_read_data_into_fd()` requires `ARCHIVE_STATE_DATA`.
- It checks whether the destination descriptor is a regular file. If yes, sparse gaps are emitted by `lseek`; otherwise it allocates a 16 KiB zero buffer for explicit padding writes.
- The main loop repeatedly calls `archive_read_data_block()` to receive `(buffer, size, target_offset)` tuples from the current entry.
- If the next block’s offset is ahead of the current output position, `pad_to()` moves or fills the gap.
- The block payload is then written out in chunks capped by `MAX_WRITE` (1 MiB), updating the actual output position as partial writes complete.
- After the loop, if the entry ended with a final sparse hole, the function pads that trailing region as well.
- The helper translates upstream `ARCHIVE_EOF` into success and propagates any other error code.

## Dependencies
- Depends on `archive.h` and `archive_private.h`.
- Uses POSIX descriptor primitives: `fstat`, `lseek`, and `write`.
- Relies on `archive_read_data_block()` from the generic read API to provide sparse-aware block offsets.

## Integration Points
- Intended for applications that want a simple “extract payload to fd” path without manually handling sparse holes.
- Consumes whatever format-specific sparse mapping the active read format exposes through `archive_read_data_block()`.
- Related extraction code in `archive_read_extract2.c` uses `archive_write_disk` instead; this helper is the lower-level alternative when the caller owns the destination descriptor.

## Risks
- Non-seekable outputs may require large zero-fills for sparse files, which can be expensive in time and storage.
- The helper assumes block offsets are monotonic and consistent; malformed or buggy format readers could produce incorrect sparse output.
- Partial writes are handled, but repeated short writes can still be expensive because the loop remains fully synchronous.
- Trailing sparse hole handling depends on the last `target_offset` returned from the block API, so upstream format bugs are visible here.

## Test / Build Signals
- The `archive_check_magic()` guard makes misuse easy to catch in tests.
- Behavior should be tested against both regular-file outputs and pipes/sockets to cover the `lseek` and zero-fill branches.
- Sparse files are a key signal for correctness because the implementation is designed specifically around offset-preserving `archive_read_data_block()` semantics.

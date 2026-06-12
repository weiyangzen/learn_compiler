# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_write_open_fd.c

## Purpose
This file adapts a raw file descriptor into a libarchive write target. It is the lowest-friction sink for archive output when the caller already owns an `int fd`.

## Important APIs/Data Structures
- `struct write_fd_data { int fd; }`: tiny client state wrapper passed into `archive_write_open2`.
- `archive_write_open_fd(struct archive *a, int fd)`: public entry point.
- Callback trio: `file_open`, `file_write`, `file_free`.

## Control Flow
- `archive_write_open_fd` allocates wrapper state, stores the descriptor, forces binary mode on Windows/Cygwin, and registers the callbacks with `archive_write_open2`.
- `file_open` runs `fstat`, configures skip-file protection for regular files, and sets default last-block padding policy based on descriptor type.
- `file_write` loops on `write(2)`, retrying `EINTR` and surfacing other errors through `archive_set_error`.
- `file_free` releases the wrapper but does not close the descriptor; ownership stays with the caller.

## Dependencies
- Standard/POSIX I/O: `fstat`, `write`, `struct stat`, `S_ISREG/S_ISCHR/S_ISBLK/S_ISFIFO`.
- Platform-specific binary mode: `setmode(..., O_BINARY)` on Windows-family builds.
- Libarchive streaming API: `archive_write_open2`, `archive_write_set_skip_file`, `archive_write_get_bytes_in_last_block`, `archive_write_set_bytes_in_last_block`.

## Integration Points
- This is one of several transport adapters used after a format/filter pipeline has been configured on an `archive_write` object.
- Skip-file identity prevents self-inclusion when the archive output file is also being traversed as input elsewhere in libarchive clients.

## Risks
- Partial writes are delegated to the caller-facing streaming contract; the function returns after one successful `write`, so upper layers must continue calling until all data is consumed.
- The adapter deliberately does not close `fd`, which is correct for shared ownership but easy for callers to misuse.

## Test/Build Signals
- Cross-platform behavior depends on Windows binary-mode conversion and POSIX `fstat` classification.
- Good tests would cover stdout-like descriptors, regular files, interrupted writes, and self-archive skip protection.

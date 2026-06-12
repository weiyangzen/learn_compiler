# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_read_support_filter_program.c

## Purpose
This file implements the generic external-program filter backend. Other filters reuse it when native decompression is unavailable, and callers can also register arbitrary helper programs with optional input signatures.

## Important APIs/data structures
- `struct program_bidder` stores a command string, optional signature bytes, and an `inhibit` flag that prevents signature-less bidders from recursively rebidding forever.
- `struct program_filter` stores the child process handle/pid, pipe descriptors, exit status, description string, and output buffer.
- `archive_read_support_filter_program()` and `archive_read_support_filter_program_signature()` register bidders that will spawn the requested command.
- `program_bidder_bid()` either matches a fixed signature or, for signature-less filters, bids `INT_MAX` once and then suppresses future bids.
- `__archive_read_program()` constructs a live program filter by allocating buffers, creating a child with `__archive_create_child()`, and installing `program_reader_vtable`.
- `child_read()` multiplexes upstream reads with child stdin/stdout activity, forwarding compressed data to the child and reading decompressed data back.
- `child_stop()` handles orderly shutdown, waitpid/exit-status inspection, and SIGPIPE tolerance when the child exits because libarchive stopped reading early.

## Control flow
1. Registration duplicates command/signature data into bidder state and registers a bidder with a free callback.
2. During bidding, signature-based filters inspect upstream bytes; signature-less filters bid once with maximal priority.
3. When selected, `program_bidder_init()` calls `__archive_read_program()` to fork/spawn the child and hook up pipe-backed I/O.
4. `program_filter_read()` repeatedly calls `child_read()` until the output buffer fills or the child reaches EOF.
5. `child_read()` alternates between reading child output and feeding more upstream bytes into child stdin; it closes stdin when upstream ends or on write failure.
6. Close routes through `child_stop()`, then frees process-local buffers and description state.

## Dependencies
- Process and pipe primitives from `filter_fork.h`, `waitpid`, `fcntl`, `signal`, and platform-specific Windows pipe handling.
- `archive_string.h` for the dynamic `"Program: <cmd>"` filter name.
- The wider archive filter-chain API from `archive_read_private.h`.

## Integration points
- This is the common fallback used by grzip, lrzip, lzma/xz/lzip, gzip, bzip2, lz4, lzop, zstd, and any caller-defined program filters.
- Signature registration lets the generic backend participate in the same bidder competition as native filters.

## Risks
- External execution depends on environment availability, PATH resolution, and process-spawning permissions.
- Pipe coordination is subtle: deadlocks, EAGAIN handling, and platform-specific blocking behavior are all potential maintenance hazards.
- Signature-less bidding uses `INT_MAX` and an `inhibit` flag; misuse could dominate the pipeline unexpectedly or prevent later rebids.
- Child exit handling treats SIGPIPE as benign, which is pragmatic but may mask some abrupt-child-exit scenarios.

## Test/build signals
- High-value coverage includes signature-based matching, signature-less one-shot bidding, child spawn failure, upstream truncation, and abnormal child exit statuses.
- Windows and POSIX builds differ meaningfully in nonblocking pipe behavior, so cross-platform validation matters here.
- Because many other filters depend on this file for fallback, regressions propagate broadly.

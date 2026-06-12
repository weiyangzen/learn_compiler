# Research: sources/distcc/src/io.c

## Purpose
- Implements blocking-with-timeout read/write helpers and related socket/file-descriptor utilities for distcc transport code.

## Important APIs/Data Structures
- Exported functions are `dcc_get_io_timeout`, `dcc_select_for_read`, `dcc_select_for_write`, `dcc_readx`, `dcc_writex`, `tcp_cork_sock`, and `dcc_close`.
- Uses `fd_set`, `struct timeval`, and raw file descriptors; no custom structs are introduced.
- `dcc_get_io_timeout` caches the environment-derived timeout value.

## Control Flow
- Timeout helpers build `select` sets and wait for readability/writability with logged failures.
- `dcc_readx` and `dcc_writex` loop until the requested byte count is transferred or a fatal error occurs, retrying after `EAGAIN` via the select helpers.
- `tcp_cork_sock` optionally enables packet coalescing on TCP sockets based on environment and socket-type checks.
- `dcc_close` wraps `close` with consistent error logging and exit-code mapping.

## Dependencies
- Depends on `exitcode.h` and unlisted environment/socket helpers.
- Uses POSIX IO, socket APIs, and TCP socket options.

## Integration Points
- Shared by remote compilation, include-server communication, monitor notification, and bulk data transfer paths.
- Serves as the low-level reliability layer beneath distcc’s RPC-like helper functions.

## Risks
- Retry loops and timeout selection are central to correctness; mistakes can hang transports or produce truncated transfers.
- Environment-controlled timeouts and `TCP_CORK` behavior can create hard-to-reproduce field differences.

## Test/Build Signals
- High-value integration surface for socket-pair and pipe-based tests.
- Broad reuse across the listed sources makes this a critical portability module.

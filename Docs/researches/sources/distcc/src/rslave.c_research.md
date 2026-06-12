# Research: sources/distcc/src/rslave.c

## Purpose
Provides a simple asynchronous DNS lookup facility by forking a fixed pool of helper processes that handle `gethostbyname()` calls on behalf of the main process.

## Important APIs/data structures
- `struct rslave_s` carries two pipes and child PIDs.
- Request/result records are `struct rslave_request_s` and `struct rslave_result_s`.
- `rslave_init()` creates the pipes and forks `rslave_NSLAVES` helpers.
- `rslave_gethostbyname()` packages a hostname and integer ID into a request.
- `rslave_readResult()` and `rslave_writeResult()` move fixed-size result structs across the pipe.

## Control flow
The parent creates shared request/result pipes, forks helpers, closes the opposite pipe ends, and later writes lookup requests. Each child loops in `be_a_dnsslave()`: read request, call `gethostbyname()`, populate IPv4 address bytes plus `h_errno`, write the result, and exit when the input pipe closes or a write fails.

## Dependencies
Uses plain POSIX process and pipe primitives plus the legacy resolver API from `<netdb.h>`. It is intentionally isolated from most of the rest of distcc.

## Integration points
This module is a utility for host resolution in code paths that want nonblocking DNS behavior while keeping the main process responsive. Callers can select/poll on `rslave_getfd_fromSlaves()`.

## Risks
The implementation is IPv4-only and `gethostbyname()`-based. Requests are unordered, results can arrive from any helper, and there is no shutdown API beyond process exit. Pipe writes assume complete struct-sized transfers and do not handle partial I/O. Hostname copying uses `strncpy()` into a fixed-size field and may silently truncate.

## Test/build signals
Basic signals are successful fork/pipe setup and correct resolution of submitted hostnames into 4-byte addresses. The file contains a TODO noting the lack of `rslave_shutdown()`, which is a maintenance signal rather than a test.

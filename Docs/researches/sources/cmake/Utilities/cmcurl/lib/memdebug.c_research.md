# Research: sources/cmake/Utilities/cmcurl/lib/memdebug.c

## Purpose
`memdebug.c` implements curl's memory/file/socket debugging wrappers. When enabled, it interposes on allocation and descriptor operations, logs them, can force allocation failures, and optionally records stack traces for easier leak and failure analysis.

## Important APIs and Data Structures
- `struct memdebug` prefixes user allocations with the tracked payload size while preserving strict alignment.
- `curl_dbg_memdebug()` configures the log destination and one-time subsystem initialization.
- `curl_dbg_memlimit()` enables a countdown that forces allocation failures after a chosen number of successful calls.
- `curl_dbg_malloc()`, `curl_dbg_calloc()`, `curl_dbg_strdup()`, `curl_dbg_realloc()`, and `curl_dbg_free()` wrap heap operations.
- `curl_dbg_socket()`, `curl_dbg_socketpair()`, `curl_dbg_accept()`, `curl_dbg_accept4()`, `curl_dbg_mark_sclose()`, and `curl_dbg_sclose()` log descriptor lifecycle events.
- `curl_dbg_fopen()`, `curl_dbg_freopen()`, `curl_dbg_fdopen()`, and `curl_dbg_fclose()` do the same for `FILE *` handles.
- `curl_dbg_log()` is the general logging entry point; `curl_dbg_cleanup()` flushes and closes the log.

## Control Flow
- The entire file is active only under `CURL_MEMDEBUG`.
- `curl_dbg_memdebug()` lazily opens the log, initializes the optional mutex and backtrace state, and registers `curl_dbg_cleanup()` with `atexit()`.
- Allocation wrappers first call `countcheck()`; if the configured limit is exhausted, they log failure, set `errno = ENOMEM`, optionally dump a backtrace, and return failure.
- Successful allocations store metadata in the prefixed `struct memdebug` block and return the aligned payload pointer.
- `curl_dbg_realloc()` holds the debug mutex across the underlying reallocation and log write so log ordering stays stable.
- Logging is buffered in `membuf`; `curl_dbg_vlog()` flushes that buffer when it would overflow.
- Cleanup flushes any buffered log data, closes the log file when it is not stdout/stderr, and destroys the mutex.

## Dependencies
- The file depends on `urldata.h`, `curl_threads.h`, and `curlx/fopen.h`.
- Optional integrations are controlled by `USE_MUTEX` and `USE_BACKTRACE`.
- Logging formatting relies on `curl_mfprintf()`/`curl_mvsnprintf()` from the custom printf layer.

## Integration Points
- This file is designed to be used via macro interposition elsewhere in curl so ordinary memory and descriptor operations resolve to these wrappers in debug builds.
- It integrates with LSAN behavior explicitly by flushing and closing before process termination.
- The wrappers preserve the underlying operation signatures closely, which minimizes friction for the rest of the codebase.

## Risks
- The file itself warns against multi-threaded test programs; even with optional mutex support, the tooling is intentionally simple rather than fully concurrency-hardened.
- Metadata-prefix allocation schemes depend on every free path using the paired debug free routine.
- Failure injection via `memlimit` is global process state, so unrelated tests can interfere if initialization is not isolated.
- Buffered logging reduces syscall overhead but risks losing recent lines on abnormal termination if sync mode is not enabled.

## Test/Build Signals
- The module only exists when `CURL_MEMDEBUG` is defined.
- `USE_BACKTRACE`, `USE_MUTEX`, and `MEMDEBUG_LOG_SYNC` materially change runtime behavior.
- The presence of broad wrapper coverage for memory, sockets, and files is itself a build/debug signal that a diagnostic configuration is active.

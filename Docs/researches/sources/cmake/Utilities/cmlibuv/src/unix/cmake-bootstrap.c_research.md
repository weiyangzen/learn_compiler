# Research: sources/cmake/Utilities/cmlibuv/src/unix/cmake-bootstrap.c

## Purpose
This file is a bootstrap stub layer used in reduced-feature CMake/libuv builds. It provides dummy implementations for APIs that the bootstrap configuration does not support, satisfying the linker while intentionally disabling functionality.

## Important APIs/Data Structures
- Stubs cover async I/O, filesystem events, threadpool submission, UDP open/close, TTY close, process-title cleanup, pthread wrappers, mutex/rwlock primitives, and several Linux syscall helpers.
- Most functions either do nothing, return `0`, return `-EINVAL`, return `UV_ENOSYS`, or `abort()` in the case of unsupported threadpool work submission.

## Control Flow
- There is almost no real runtime flow. Each function short-circuits immediately.
- `uv_once()` is the only meaningful algorithm here: it implements a single-byte guard that invokes the callback once in a non-thread-safe bootstrap-friendly way.
- Unsupported work submission calls `abort()` to fail loudly if code unexpectedly tries to use the missing threadpool.

## Dependencies
- Internal headers: `uv.h`, `internal.h`.
- Some stubs are conditionally compiled for Linux or AIX.

## Integration Points
- Bootstrap builds link this file instead of full-featured implementations for async, threadpool, FS notifications, and synchronization.
- The rest of the codebase can still compile against the same symbols, but runtime capability is intentionally reduced.

## Risks
- The stubs can hide missing-feature usage until runtime, especially when they return success-like values for no-op operations.
- `uv_once()` here is not equivalent to the full implementation under concurrency, which is acceptable only in the restricted bootstrap environment.
- Any code path that unexpectedly reaches `uv__work_submit()` will abort.

## Test/Build Signals
- The file’s existence is itself a build signal: it is for bootstrap/minimal builds, not normal full-feature configurations.
- Many functions return `ENOSYS` or dummy success, so bootstrap-specific tests must validate feature absence rather than normal behavior.

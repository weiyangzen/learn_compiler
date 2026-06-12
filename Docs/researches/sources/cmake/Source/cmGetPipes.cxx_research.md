# Research: sources/cmake/Source/cmGetPipes.cxx

## Purpose

This file provides a small cross-platform helper, `cmGetPipes`, that creates a pipe pair and returns libuv-style translated error codes instead of raw OS-specific failures.

## Important APIs And Data Structures

- `int cmGetPipes(int* fds)`: fills `fds[0]` and `fds[1]` with read/write descriptors and returns `0` on success.
- Windows implementation uses `SECURITY_ATTRIBUTES`, `CreatePipe`, `_open_osfhandle`, and `uv_translate_sys_error`.
- POSIX implementation uses `pipe`, `fcntl(FD_CLOEXEC)`, `close`, and `uv_translate_sys_error(errno)`.

## Control Flow

Compilation splits on Windows versus non-Windows/Cygwin. On Windows, the function creates non-inheritable pipe handles, converts them to CRT file descriptors, and closes the raw handles if conversion fails. On POSIX, it creates a pipe and immediately marks both ends `FD_CLOEXEC`; failure at either stage closes both descriptors and returns a translated libuv error code.

## Dependencies

Direct dependencies are `cmGetPipes.h`, libuv headers via `cm3p/uv.h`, `fcntl.h`, and platform-specific system headers such as `<io.h>` or `<unistd.h>`.

## Integration Points

- Serves as a low-level utility for process-management code elsewhere in CMake.
- Returns libuv-compatible error values, aligning with higher-level code that already interprets `uv_translate_sys_error` results.

## Risks

- Resource leaks are possible if future edits forget the close-on-error cleanup paths.
- The helper deliberately normalizes errors but not semantics; descriptor inheritance and handle conversion remain platform-specific concerns.

## Test/Build Signals

- Build signals are platform-specific compilation on Windows and POSIX.
- Runtime tests should verify descriptor creation, `FD_CLOEXEC` on POSIX, and proper error propagation when pipe creation or descriptor conversion fails.

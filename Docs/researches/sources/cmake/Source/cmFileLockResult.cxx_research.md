# Research: sources/cmake/Source/cmFileLockResult.cxx

## Purpose
This file implements the concrete result values and user-facing messages for file-lock operations. It translates platform error sources into a small, portable result vocabulary.

## Important APIs/Data Structures
- Factory methods `MakeOk`, `MakeSystem`, `MakeTimeout`, `MakeAlreadyLocked`, `MakeInternal`, and `MakeNoFunction`.
- `IsOk` is the primary success predicate.
- `GetOutputMessage` maps the internal enum to printable output, using `strerror` on POSIX and `FormatMessageA` on Win32.
- The private constructor stores both an `ErrorType` and an OS error code.

## Control Flow
`MakeSystem` captures the current platform error source immediately (`errno` or `GetLastError`). `GetOutputMessage` then branches by `ErrorType`, returning fixed strings for logical outcomes and consulting the OS for `SYSTEM` failures. Win32 formatting has a fallback string if `FormatMessageA` itself fails.

## Dependencies
The file depends on `<cerrno>`, `<cstring>`, and Win32 headers when `_WIN32` is defined.

## Integration Points
Every lock-related file in this subset uses this result type. `cmFileLock` produces it, `cmFileLockPool` forwards it, and callers can render diagnostics through `GetOutputMessage`.

## Risks
System-error reporting depends on capturing `errno`/`GetLastError` before later library calls disturb it. The Win32 path returns a generic internal-error string if formatting fails, which can hide the original code. Message text is intentionally simple and may not preserve machine-readable detail.

## Test/Build Signals
Useful checks include stable mapping for each logical result, preservation of system error messages, and platform-specific formatting behavior. Build sensitivity is the `_WIN32` branch and the availability of `FormatMessageA`.

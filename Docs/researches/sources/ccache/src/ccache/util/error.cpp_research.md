# Research: sources/ccache/src/ccache/util/error.cpp

## Purpose
Implements Windows-specific formatting of system error codes into readable strings.

## Important APIs/data structures
The only function is `util::win32_error_message(uint32_t error_code)`, guarded by `_WIN32`.

## Control flow
The function calls `FormatMessageA`, trims trailing CR/LF characters from the resulting buffer, frees the system-allocated buffer, and returns the cleaned string.

## Dependencies
Depends on Win32 API declarations from `wincompat.hpp`.

## Integration points
Used by Windows process-spawn and helper-connection code to emit meaningful diagnostics instead of numeric error codes.

## Risks
The function exists only on Windows, so cross-platform callers must keep conditional compilation aligned with the header. Message formatting quality also depends on OS locale/system message availability.

## Test/build signals
This is a narrow compatibility helper; its main validation comes from clearer Windows error logs rather than complex functional testing.

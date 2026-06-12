# Research: sources/ccache/src/third_party/win32-compat/win32/winerror_to_errno.h

## Purpose
This inline header maps Win32 and Winsock error codes to POSIX `errno` values so higher-level ccache code can present or branch on portable error categories.

## Important APIs/Data Structures
- `inline int winerror_to_errno(unsigned long winerror)` is the only API.
- It recognizes HRESULT-wrapped FACILITY_WIN32 values, selected Winsock codes, and a large switch table for common Win32 filesystem/process errors.
- The mapping is based on CPython’s Windows errno map, as noted in the file comment.

## Control Flow
The function first unwraps HRESULT-style `0x80070000` values to bare Win32 error codes. It then special-cases the Winsock range `10000-11999`, returning either raw errno-compatible values for well-known aliases or the original code otherwise. Finally, it switches over Win32 constants and returns a best-fit `errno`, defaulting to `EINVAL` for unknown or generic invalid-parameter-style failures.

## Dependencies
The file depends on `<errno.h>` and `<winerror.h>`. It is header-only and has no ccache-specific dependencies.

## Integration Points
Any Windows-facing ccache code that receives Win32 API failures can include this header to normalize error reporting into `errno` space. Because the function is inline, it integrates cheaply into utility layers without requiring a separate library object.

## Risks
Error-code translation is necessarily lossy. Several distinct Windows failures collapse into the same `errno`, and unknown values default to `EINVAL`, which can hide specificity. The map is also static; if ccache starts depending on new Windows APIs or error classes, this table may need expansion to avoid misleading diagnostics.

## Test/Build Signals
There are no direct tests for this header in the listed files. Validation is therefore mostly indirect through Windows runtime behavior and any tests that inspect errno-based error handling after Win32 failures.

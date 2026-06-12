# Research: sources/cmake/Utilities/cmlibuv/src/strscpy.c

## Purpose
This file implements `uv__strscpy()`, libuv’s small safe string-copy helper modeled after the Linux kernel API. It provides guaranteed NUL termination when the destination size is non-zero and a libuv-style truncation signal.

## Important APIs/Data Structures
- `ssize_t uv__strscpy(char* d, const char* s, size_t n)` is the only API.
- It returns the number of bytes copied on success or `UV_E2BIG` if the destination is too small.
- `SSIZE_MAX` is used to guard the success return cast.

## Control Flow
- The function copies byte-by-byte until either the destination limit is reached or a source NUL is copied.
- If the NUL terminator is seen within bounds, it returns the copied byte count.
- If the destination fills first, it backtracks one byte when possible, forcibly writes a terminator, and returns `UV_E2BIG`.
- When `n == 0`, the loop never runs and the function returns `0`, leaving the destination untouched.

## Dependencies
- Header `strscpy.h`.
- `<limits.h>` for `SSIZE_MAX`.

## Integration Points
- `inet.c`, `core.c`, `aix.c`, and other internal files use this helper when they need bounded copies with explicit truncation detection.
- The declaration and contract documentation live in `strscpy.h`.

## Risks
- The return convention is not identical to `strlcpy()` or `snprintf()`, so callers must check `UV_E2BIG` explicitly.
- `n == 0` returns success-like `0`, which is intentional but easy for callers to misread.

## Test/Build Signals
- The implementation is tiny and platform-neutral.
- Correctness is mostly about edge cases: zero-length destination, exact fit, and one-byte truncation behavior.

# Research: sources/cmake/Utilities/cmlibuv/src/win/snprintf.c

## Purpose
This file supplies a compatibility `snprintf()` implementation for older MSVC toolchains where `_snprintf()` does not guarantee NUL termination on overflow.

## Important APIs/data structures
- `int snprintf(char* buf, size_t len, const char* fmt, ...)`: shim implementation compiled only when `_MSC_VER < 1900`.
- Uses `_vscprintf()` to compute the would-be output length and `vsnprintf_s(..., _TRUNCATE, ...)` to write a bounded, always-terminated result.

## Control flow
- If the compiler is MSVC 2013 or older, the file defines `snprintf`.
- The function opens a `va_list`, computes the formatted length, writes the truncated-safe output, closes the `va_list`, and returns the full formatted length.
- On newer compilers the file compiles to nothing.

## Dependencies
- Standard headers `stdio.h` and `stdarg.h`.
- MSVC-specific formatting helpers `_vscprintf` and `vsnprintf_s`.

## Integration points
- Provides a build-time portability shim used implicitly wherever the Windows libuv/CMake code relies on `snprintf` semantics.
- There are no libuv runtime dependencies here; this is purely a compatibility unit.

## Risks
- The implementation uses the same `va_list` for `_vscprintf()` and `vsnprintf_s()` without a `va_copy`, which is usually tolerated on MSVC but is exactly the kind of portability edge this file exists to manage.
- Because it is conditionally compiled, mismatched compiler/version detection could lead to duplicate or missing `snprintf` definitions.

## Test/build signals
- Build signal: only relevant on legacy MSVC builds; modern toolchains bypass it entirely.
- Useful coverage is a small compatibility test that verifies truncation still NUL-terminates and that the return value reflects the untruncated formatted length.

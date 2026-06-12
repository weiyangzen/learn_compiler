# Research: sources/dtc/util.h

## Purpose
This header declares the shared utility surface for dtc/libfdt tools and supplies a small amount of inline policy: fatal allocation wrappers, usage/version helpers, formatting attributes, and convenience macros for consistent CLI programs.

## Important APIs/data structures
- Attribute macros: `PRINTF`, `NORETURN`.
- Inline fatal helpers: `die`, `xmalloc`, `xrealloc`.
- Shared declarations for string, path, I/O, decode, print, and usage helpers from `util.c`.
- CLI helper macros: `usage(errmsg)`, `util_getopt_long()`, `USAGE_COMMON_*`, `case_USAGE_COMMON_FLAGS`.

## Control flow
- No standalone runtime flow, but several inline functions terminate the process on failure.
- The usage macro family standardizes how small utilities connect synopsis/option tables to `util_usage()`.
- The type-decoding documentation block defines the accepted mini-language used by callers and tests.

## Dependencies
- Includes `stdlib.h`, `stdarg.h`, `stdbool.h`, and `getopt.h`.
- Expects `fprintf`, `vfprintf`, and `exit` to be available via other included headers in translation units.

## Integration points
- Acts as the contract consumed by dtc helper utilities and tests such as `utilfdt_test.c`.
- Pairs directly with `util.c`; comments in the header are validated by the test suite.

## Risks
- Because `die`, `xmalloc`, and `xrealloc` are inline and fatal, accidental use in library-like contexts prevents graceful recovery.
- The macros assume callers define standard `usage_*` symbols correctly; mismatch would fail at compile time in a non-obvious way.

## Test/build signals
- The detailed doc comments and usage macros indicate this header is meant for repeated inclusion across many small binaries.
- `PRINTF` attributes show build-time warning quality is part of the intended API contract.

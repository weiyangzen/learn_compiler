# Research: sources/gcc/gcc/testsuite/gcc.dg/cpp/c23-delimited-escape-seq-2.c

## Purpose
This companion test to `c23-delimited-escape-seq-1.c` verifies that the same delimited escape sequences become hard failures under `-pedantic-errors`. The semantic comparisons remain in place, but the primary contract is diagnostic severity escalation from warning to error.

## Important APIs/Data Structures
The structure mirrors the warning-based file: DejaGnu directives, `wchar.h`, typedefs using `__CHAR16_TYPE__` and `__CHAR32_TYPE__`, constant pointers `a` through `l`, a compile-time `#if` equivalence check, `#error Bad`, and a runtime `main()` guarded by `__builtin_abort()`. The difference is that every expected diagnostic uses `dg-error`.

## Control Flow
The file starts with global literal initializers that intentionally trigger pedantic errors, then performs a large preprocessor-time comparison between delimited and traditional escapes. Finally, `main()` contains the same runtime equality checks as the warning variant. Even though hard diagnostics are expected, the preserved runtime checks ensure the source still documents intended semantic equivalence if the extension is parsed.

## Dependencies
Dependencies are the GCC C front end, the preprocessor, `wchar.h`, target `wchar` support, builtin type macros, `__builtin_abort`, and DejaGnu. No external test source is included.

## Integration Points
This test binds together feature recognition, standards-mode gating, pedantic severity handling, and literal-value decoding. It is especially useful for ensuring that a front-end change does not accidentally leave one context as a warning while another is promoted to an error.

## Risks
Like its sibling, this file is fragile with respect to diagnostic text, target character model differences, and language-version policy changes. Because it contains many expected errors, any parser recovery change can also shift line associations and break harness matching.

## Test/Build Signals
The expected signal is compilation that reports `dg-error` matches for every delimited escape use under `-std=c23 -pedantic-errors -Wno-c++-compat`. The embedded `#if` must not fire `#error Bad`, and the file must remain syntactically processable enough for the harness to observe all intended diagnostics.

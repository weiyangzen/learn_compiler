# Research: sources/gcc/gcc/testsuite/gcc.dg/cpp/c17-ucn-1.c

## Purpose
This test checks how GCC handles universal character names (UCNs) that map to code points disallowed by the C17 rules when strict diagnostics are enabled. It is a negative compile-only test: every listed UCN form is expected to trigger an error under `-std=c17 -pedantic-errors`.

## Important APIs/Data Structures
The file is built around DejaGnu directives: `dg-do compile`, `dg-options`, and repeated `dg-error` annotations. The code itself uses `#if` expressions with wide character constants like `U'\u0000'` and object initializers like `U"\u0000"` so the test covers both character literal parsing and string literal parsing. There are no user-defined data structures; the repeated declarations such as `void *tu0` act as probes for front-end diagnostics.

## Control Flow
Control flow is purely compile-time and linear. For each code point from `0x0000` through `0x0023`, the file emits one `#if` expression using `\uXXXX` and one using `\UXXXXXXXX`, then mirrors both forms in string literals. Each occurrence is annotated to require the same diagnostic text. No runtime path exists.

## Dependencies
The test depends on the GCC C front end, the preprocessor's expression parser, and the DejaGnu testsuite harness that interprets `dg-*` comments. It does not include headers or rely on other source files.

## Integration Points
This file integrates with GCC's conformance testing for C17 lexical analysis. It exercises the path where preprocessing constant expressions and literal token parsing both consult the UCN validity rules, and it verifies that pedantic violations are promoted to hard errors.

## Risks
The test is intentionally repetitive and therefore brittle to wording changes in the diagnostic text. It also assumes all invalid code points in the enumerated range produce the same message across both `\u` and `\U` spellings and across preprocessor and parser contexts.

## Test/Build Signals
Successful execution means compilation fails only in the expected places and each site emits a `dg-error` matching `is not a valid universal character`. The active mode is `-std=c17 -pedantic-errors`, so missing diagnostics, downgraded warnings, or changed wording would all surface as test failures.

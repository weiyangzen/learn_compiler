# Research: sources/gcc/gcc/testsuite/gcc.dg/c11-align-1.c

## Purpose
Exercises C11 alignment syntax and semantics, including `_Alignas`, `_Alignof`, declarations, and conformance diagnostics. File banner: Test C11 alignment support. Test valid code.

## Important APIs/Data Structures
Locally defined functions that encode the testcase: `func`. Important types or aggregates: `struct s`, `enum e`.

## Control Flow
Control flow is organized through helper routines such as `func` that encode the cases GCC must accept, reject, or optimize. Because the testcase is compile-only, the interesting path is front-end parsing plus middle-end warning emission rather than runtime behavior.

## Dependencies
Source-level dependencies are `<stddef.h>`. DejaGnu drives it with option sets such as `-std=c11 -pedantic-errors`.

## Integration Points
Its integration point is mostly through the C front end, standard library pattern recognition, or optimizer transformations rather than an explicit `__builtin_*` call. The harness judges success from diagnostics or execution outcome without extra artifact scans. For the C11 cases, the main integration point is the C parser and semantic analyzer enforcing standard-specific rules.

## Risks
This file is sensitive to wording and placement of diagnostics; legitimate compiler refactors can break the test if messages or warning timing shift.

## Test/Build Signals
Harness mode is `compile` with options `-std=c11 -pedantic-errors`. Inline expectations record 1 warnings, 0 errors, 0 final scans, and 0 skip directives. 1 expected warning annotations, 0 expected error annotations, and 0 `dg-final` post-checks are embedded in the source.

# Research: sources/gcc/gcc/testsuite/gcc.dg/c11-align-2.c

## Purpose
Exercises C11 alignment syntax and semantics, including `_Alignas`, `_Alignof`, declarations, and conformance diagnostics. File banner: Test C11 alignment support. Test valid code using stdalign.h.

## Important APIs/Data Structures
Locally defined functions that encode the testcase: `func`, `main`. Key macros: `str`, `xstr`. Important types or aggregates: `struct s`, `enum e`.

## Control Flow
Execution centers on `main`, which performs direct result checks and usually calls `abort` or a sentinel failure hook on mismatch. `dg-do run` adds an execution-time oracle, so GCC must both lower the feature correctly and preserve semantics through optimization.

## Dependencies
Source-level dependencies are `<stdalign.h>`, `<stddef.h>`. DejaGnu drives it with option sets such as `-std=c11 -pedantic-errors`.

## Integration Points
Its integration point is mostly through the C front end, standard library pattern recognition, or optimizer transformations rather than an explicit `__builtin_*` call. The harness judges success from diagnostics or execution outcome without extra artifact scans. For the C11 cases, the main integration point is the C parser and semantic analyzer enforcing standard-specific rules.

## Risks
This file is sensitive to wording and placement of diagnostics; legitimate compiler refactors can break the test if messages or warning timing shift.

## Test/Build Signals
Harness mode is `run` with options `-std=c11 -pedantic-errors`. Inline expectations record 1 warnings, 0 errors, 0 final scans, and 0 skip directives. 1 expected warning annotations, 0 expected error annotations, and 0 `dg-final` post-checks are embedded in the source.

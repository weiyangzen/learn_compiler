# Research: sources/gcc/gcc/testsuite/gcc.dg/c11-atomic-3.c

## Purpose
Exercises `_Atomic` type formation, assignments, qualifiers, and diagnostics so GCC's C11 atomic type system matches the standard. File banner: Test for _Atomic in C11. Test of invalid code.

## Important APIs/Data Structures
Locally defined functions that encode the testcase: `func`, `func2`, `func3`, `func4`. Important types or aggregates: `v8`, `v14`, `struct s`, `struct t`, `struct abf`, `struct v11`.

## Control Flow
Control flow is organized through helper routines such as `func`, `func2`, `func3`, `func4` that encode the cases GCC must accept, reject, or optimize. Because the testcase is compile-only, the interesting path is front-end parsing plus middle-end warning emission rather than runtime behavior.

## Dependencies
The file is largely self-contained and leans on GCC builtins or plain declarations instead of external headers. DejaGnu drives it with option sets such as `-std=c11 -pedantic-errors`.

## Integration Points
Its integration point is mostly through the C front end, standard library pattern recognition, or optimizer transformations rather than an explicit `__builtin_*` call. The harness judges success from diagnostics or execution outcome without extra artifact scans. For the C11 cases, the main integration point is the C parser and semantic analyzer enforcing standard-specific rules.

## Risks
This file is sensitive to wording and placement of diagnostics; legitimate compiler refactors can break the test if messages or warning timing shift.

## Test/Build Signals
Harness mode is `compile` with options `-std=c11 -pedantic-errors`. Inline expectations record 0 warnings, 83 errors, 0 final scans, and 0 skip directives. 0 expected warning annotations, 83 expected error annotations, and 0 `dg-final` post-checks are embedded in the source.

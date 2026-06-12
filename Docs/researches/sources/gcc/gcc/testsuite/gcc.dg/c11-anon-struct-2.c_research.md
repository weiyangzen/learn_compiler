# Research: sources/gcc/gcc/testsuite/gcc.dg/c11-anon-struct-2.c

## Purpose
Tests C11 anonymous structure and union support, including name injection rules and invalid redeclaration or access patterns. File banner: Test for anonymous structures and unions in C11. Test for invalid cases.

## Important APIs/Data Structures
Locally defined functions that encode the testcase: `f`. Important types or aggregates: `i`, `struct s0`, `struct s1`, `struct s2`, `struct s3`, `struct s4`, `struct s`, `struct s5`.

## Control Flow
Because the testcase is compile-only, the interesting path is front-end parsing plus middle-end warning emission rather than runtime behavior.

## Dependencies
The file is largely self-contained and leans on GCC builtins or plain declarations instead of external headers. DejaGnu drives it with option sets such as `-std=c11 -pedantic-errors`.

## Integration Points
Its integration point is mostly through the C front end, standard library pattern recognition, or optimizer transformations rather than an explicit `__builtin_*` call. The harness judges success from diagnostics or execution outcome without extra artifact scans.

## Risks
This file is sensitive to wording and placement of diagnostics; legitimate compiler refactors can break the test if messages or warning timing shift.

## Test/Build Signals
Harness mode is `compile` with options `-std=c11 -pedantic-errors`. Inline expectations record 0 warnings, 5 errors, 0 final scans, and 0 skip directives. 0 expected warning annotations, 5 expected error annotations, and 0 `dg-final` post-checks are embedded in the source.

# Research: sources/gcc/gcc/testsuite/gcc.dg/builtin-stpncpy.c

## Purpose
Exercises `__builtin_stpncpy` folding and warning behavior so front-end expansion and object-size reasoning stay aligned with libc semantics. File banner: Verify that no -Wstringop-overflow warning is issued for stpncpy with constant size. (Some tests cause -Wstringop-truncation and that's expected).

## Important APIs/Data Structures
Builtin entry points under test: `__builtin_stpncpy`. Locally defined functions that encode the testcase: `range`, `test_cst`, `test_rng`. Key macros: `SIZE_MAX`, `stpncpy`, `R`. Important types or aggregates: `size_t`.

## Control Flow
Control flow is organized through helper routines such as `test_cst`, `test_rng` that encode the cases GCC must accept, reject, or optimize. Because the testcase is compile-only, the interesting path is front-end parsing plus middle-end warning emission rather than runtime behavior.

## Dependencies
The file is largely self-contained and leans on GCC builtins or plain declarations instead of external headers. DejaGnu drives it with option sets such as `-O2 -Wall -Wno-array-bounds -Wno-restrict -Wno-stringop-truncation`.

## Integration Points
It integrates directly with GCC builtin recognition for `__builtin_stpncpy`. The harness judges success from diagnostics or execution outcome without extra artifact scans.

## Risks
This file is sensitive to wording and placement of diagnostics; legitimate compiler refactors can break the test if messages or warning timing shift.

## Test/Build Signals
Harness mode is `compile` with options `-O2 -Wall -Wno-array-bounds -Wno-restrict -Wno-stringop-truncation`. Inline expectations record 2 warnings, 0 errors, 0 final scans, and 0 skip directives. 2 expected warning annotations, 0 expected error annotations, and 0 `dg-final` post-checks are embedded in the source.

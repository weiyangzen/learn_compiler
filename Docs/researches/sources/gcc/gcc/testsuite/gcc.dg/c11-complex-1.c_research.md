# Research: sources/gcc/gcc/testsuite/gcc.dg/c11-complex-1.c

## Purpose
Exercises C11 complex-number semantics and constant construction to keep front-end typing and folding aligned with the standard. File banner: Test complex divide does not have the bug identified in N1496.

## Important APIs/Data Structures
Builtin entry points under test: `__builtin_complex`, `__builtin_isnan`, `__builtin_nanf`. Locally defined functions that encode the testcase: `main`. Key macros: `CMPLX`, `CMPLXF`, `CMPLXL`, `NAN`, `isnan`.

## Control Flow
Execution centers on `main`, which performs direct result checks and usually calls `abort` or a sentinel failure hook on mismatch. `dg-do run` adds an execution-time oracle, so GCC must both lower the feature correctly and preserve semantics through optimization.

## Dependencies
The file is largely self-contained and leans on GCC builtins or plain declarations instead of external headers. DejaGnu drives it with option sets such as `-std=c11 -pedantic-errors`.

## Integration Points
It integrates directly with GCC builtin recognition for `__builtin_complex`, `__builtin_isnan`, `__builtin_nanf`. The harness judges success from diagnostics or execution outcome without extra artifact scans.

## Risks
Main risk is regression masking: small, focused tests cover narrow semantics and may miss interactions outside the encoded cases.

## Test/Build Signals
Harness mode is `run` with options `-std=c11 -pedantic-errors`. Inline expectations record 0 warnings, 0 errors, 0 final scans, and 0 skip directives. The file relies on successful compile, link, or run completion rather than inline diagnostic counts.

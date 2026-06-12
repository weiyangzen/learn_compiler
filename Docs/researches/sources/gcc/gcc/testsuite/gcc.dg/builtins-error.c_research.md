# Research: sources/gcc/gcc/testsuite/gcc.dg/builtins-error.c

## Purpose
Covers recognition, folding, diagnostics, or code generation for GCC builtins; each numbered testcase targets a narrow regression or builtin family. File banner: No descriptive banner beyond DejaGnu directives.

## Important APIs/Data Structures
Builtin entry points under test: `__builtin_fpclassify`, `__builtin_isfinite`, `__builtin_isgreater`, `__builtin_isgreaterequal`, `__builtin_isinf`, `__builtin_isinf_sign`, `__builtin_isless`, `__builtin_islessequal`, `__builtin_islessgreater`, `__builtin_isnan`, and 3 more. Locally defined functions that encode the testcase: `test1`, `test2`, `test3`, `test4`. Important types or aggregates: `struct X`.

## Control Flow
Control flow is organized through helper routines such as `test1`, `test2`, `test3`, `test4` that encode the cases GCC must accept, reject, or optimize. Because the testcase is compile-only, the interesting path is front-end parsing plus middle-end warning emission rather than runtime behavior.

## Dependencies
The file is largely self-contained and leans on GCC builtins or plain declarations instead of external headers. It uses default testsuite driver options unless target-specific directives override them.

## Integration Points
It integrates directly with GCC builtin recognition for `__builtin_fpclassify`, `__builtin_isfinite`, `__builtin_isgreater`, `__builtin_isgreaterequal`, `__builtin_isinf`, `__builtin_isinf_sign`, `__builtin_isless`, `__builtin_islessequal`, and 5 more. The harness judges success from diagnostics or execution outcome without extra artifact scans.

## Risks
This file is sensitive to wording and placement of diagnostics; legitimate compiler refactors can break the test if messages or warning timing shift.

## Test/Build Signals
Harness mode is `compile` with options `default options`. Inline expectations record 0 warnings, 44 errors, 0 final scans, and 0 skip directives. 0 expected warning annotations, 44 expected error annotations, and 0 `dg-final` post-checks are embedded in the source.

# Research: sources/gcc/gcc/testsuite/gcc.dg/builtin-stdc-rotate-2.c

## Purpose
Validates GCC's C11 `__builtin_stdc_rotate_left` and `__builtin_stdc_rotate_right` implementation, including typing, diagnostics, and execution semantics across integer widths. File banner: No descriptive banner beyond DejaGnu directives.

## Important APIs/Data Structures
Builtin entry points under test: `__builtin_stdc_rotate_left`, `__builtin_stdc_rotate_right`. Locally defined functions that encode the testcase: `foo`. Important types or aggregates: `struct S`, `enum E`.

## Control Flow
Because the testcase is compile-only, the interesting path is front-end parsing plus middle-end warning emission rather than runtime behavior.

## Dependencies
The file is largely self-contained and leans on GCC builtins or plain declarations instead of external headers. DejaGnu drives it with option sets such as ``.

## Integration Points
It integrates directly with GCC builtin recognition for `__builtin_stdc_rotate_left`, `__builtin_stdc_rotate_right`. The harness judges success from diagnostics or execution outcome without extra artifact scans.

## Risks
This file is sensitive to wording and placement of diagnostics; legitimate compiler refactors can break the test if messages or warning timing shift. Conditional coverage depends on target integer-width support, so some subcases silently drop out on narrower configurations.

## Test/Build Signals
Harness mode is `compile` with options ``. Inline expectations record 20 warnings, 34 errors, 0 final scans, and 0 skip directives. 20 expected warning annotations, 34 expected error annotations, and 0 `dg-final` post-checks are embedded in the source.

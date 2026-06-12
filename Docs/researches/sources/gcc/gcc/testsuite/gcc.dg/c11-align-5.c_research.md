# Research: sources/gcc/gcc/testsuite/gcc.dg/c11-align-5.c

## Purpose
Exercises C11 alignment syntax and semantics, including `_Alignas`, `_Alignof`, declarations, and conformance diagnostics. File banner: Test C11 alignment support. Test invalid code.

## Important APIs/Data Structures
Builtin entry points under test: `__builtin_offsetof`, `__builtin_types_compatible_p`. Locally defined functions that encode the testcase: `foo`. Important types or aggregates: `struct s`.

## Control Flow
Because the testcase is compile-only, the interesting path is front-end parsing plus middle-end warning emission rather than runtime behavior.

## Dependencies
The file is largely self-contained and leans on GCC builtins or plain declarations instead of external headers. DejaGnu drives it with option sets such as `-std=c11 -pedantic-errors`.

## Integration Points
It integrates directly with GCC builtin recognition for `__builtin_offsetof`, `__builtin_types_compatible_p`. The harness judges success from diagnostics or execution outcome without extra artifact scans. For the C11 cases, the main integration point is the C parser and semantic analyzer enforcing standard-specific rules.

## Risks
This file is sensitive to wording and placement of diagnostics; legitimate compiler refactors can break the test if messages or warning timing shift.

## Test/Build Signals
Harness mode is `compile` with options `-std=c11 -pedantic-errors`. Inline expectations record 0 warnings, 14 errors, 0 final scans, and 0 skip directives. 0 expected warning annotations, 14 expected error annotations, and 0 `dg-final` post-checks are embedded in the source.

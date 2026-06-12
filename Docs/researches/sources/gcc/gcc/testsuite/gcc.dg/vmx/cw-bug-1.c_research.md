# Research: sources/gcc/gcc/testsuite/gcc.dg/vmx/cw-bug-1.c

## Purpose
- Guards a compact regression where a vector initialized with a macro literal should compare equal to the same macro literal via `vec_any_ne`.
- The test is especially about acceptance and correct handling of all-zero vector constants.

## Important APIs and Data Structures
- The `ZERO` macro expands to an all-zero `vector unsigned char` compound literal.
- The only VMX API used is `vec_any_ne`, which should return false for identical inputs.

## Control Flow
- `main()` initializes local vector `a` from `ZERO`, then aborts if `vec_any_ne(a, ZERO)` reports any mismatch.
- Control flow is intentionally minimal so the comparison itself is the regression point.

## Dependencies
- Includes `<altivec.h>` for VMX or VSX vector types and builtin interfaces.
- Uses `<stdlib.h>` for `abort()` or other runtime support.

## Integration Points
- This file integrates with `<altivec.h>` constant literal support and predicate lowering for boolean vector tests.
- It is a runtime counterpart to compile-only constant-literal sources such as `5-10.c`.

## Risks
- The test covers only the all-zero case, so it is not a comprehensive predicate regression suite.
- Any problem that only affects nonzero patterns or other vector types would be missed.

## Test and Build Signals
- Passing means the program returns `0`; a mismatch immediately triggers `abort()`.

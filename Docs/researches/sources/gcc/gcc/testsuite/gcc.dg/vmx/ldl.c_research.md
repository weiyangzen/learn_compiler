# Research: sources/gcc/gcc/testsuite/gcc.dg/vmx/ldl.c

## Purpose
- Provides the broad VMX-family regression for `vec_ldl` on bytes, shorts, ints, bool vectors, pixel vectors, and floats.
- The purpose is to ensure the left-load builtin reproduces the expected vector image for aligned base loads.

## Important APIs and Data Structures
- The source arrays and expected vectors mirror those from `ld.c`, but the load API under test is `vec_ldl` instead of `vec_ld`.
- `init()` populates all arrays and `test()` validates each loaded vector with `vec_all_eq`.

## Control Flow
- The control flow is identical in shape to `ld.c`: fill arrays, perform one load per type at offset `0`, and compare against a whole-vector expected value.
- That parallelism makes it easier to attribute a regression to the load form rather than the data pattern.

## Dependencies
- Includes `harness.h`, which supplies `check()` and a generated `main()` wrapper around `test()`.

## Integration Points
- This source integrates with VMX left-load lowering across the standard vector families.
- It is the left-load counterpart to `ld.c` and the non-VSX counterpart to `ldl-vsx.c`.

## Risks
- Only aligned base-address cases are covered.
- The source does not attempt to validate nuanced partial-load semantics beyond the tested layout.

## Test and Build Signals
- `harness.h` supplies `main()` and `check()`, so a clean run is defined by zero `fail ...` prints and no final `abort()`.
- Eleven whole-vector equality checks provide per-family results.

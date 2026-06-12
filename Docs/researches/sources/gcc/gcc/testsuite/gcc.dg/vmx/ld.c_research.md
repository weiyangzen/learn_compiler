# Research: sources/gcc/gcc/testsuite/gcc.dg/vmx/ld.c

## Purpose
- Covers aligned `vec_ld` loads for the core VMX vector families: bytes, shorts, ints, bool vectors, pixel vectors, and floats.
- The regression goal is to verify that the load builtin maps aligned scalar arrays into the expected vector values for each element type.

## Important APIs and Data Structures
- Static aligned arrays `svuc`, `svsc`, `svbc`, `svus`, `svss`, `svbs`, `svp`, `svui`, `svsi`, `svbi`, and `svf` provide source storage.
- `init()` writes canonical lane patterns and `test()` uses `vec_ld` plus `vec_all_eq` to compare against expected vectors.

## Control Flow
- Initialization populates each array with predictable increasing or mask-like values.
- The test then performs one aligned load per type at byte offset `0` and validates the whole vector result.

## Dependencies
- Includes `harness.h`, which supplies `check()` and a generated `main()` wrapper around `test()`.

## Integration Points
- This file integrates with VMX load builtin overloading and the backend's element-order conventions across all common vector classes.
- It is the foundational load regression that companion files like `lde.c`, `ldl.c`, and `ld-vsx.c` specialize further.

## Risks
- The coverage is limited to aligned base loads, so indexed-element and left-load variants need separate tests.
- Each family is checked with one data pattern rather than a full matrix of corner cases.

## Test and Build Signals
- `harness.h` supplies `main()` and `check()`, so a clean run is defined by zero `fail ...` prints and no final `abort()`.
- Eleven whole-vector equality checks provide family-specific pass/fail labels.

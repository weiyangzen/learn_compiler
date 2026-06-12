# Research: sources/gcc/gcc/testsuite/gcc.dg/vmx/bug-3.c

## Purpose
- Stresses a longer mixed-parameter calling sequence where a `vector unsigned int` appears late in the list and the callee copies every parameter into locals before checking them.
- This increases register and stack pressure relative to shorter ABI tests and makes calling-convention mistakes easier to surface.

## Important APIs and Data Structures
- `varargsC2` takes eight scalar integers, one vector integer parameter, and a final scalar integer.
- The static vector oracle `value = {9,9,9,9}` is validated with `vec_all_eq` after the parameter is copied into local `i9`.

## Control Flow
- `test()` performs one mixed call using a vector compound literal for the ninth argument.
- Inside `varargsC2`, every parameter is first assigned into a same-typed local and only then checked, so the test covers both incoming ABI state and local assignment of vector values.

## Dependencies
- Includes `harness.h`, which supplies `check()` and a generated `main()` wrapper around `test()`.

## Integration Points
- This integrates with the VMX calling convention for long mixed argument lists and with the runtime harness.
- It complements `bug-2.c` by moving the vector parameter deeper into the signature.

## Risks
- The signature is fixed rather than variadic despite the historical function name.
- Only one vector type and one concrete call shape are exercised.

## Test and Build Signals
- `harness.h` supplies `main()` and `check()`, so a clean run is defined by zero `fail ...` prints and no final `abort()`.
- The ten labeled checks make failures fairly easy to localize to a specific argument slot.

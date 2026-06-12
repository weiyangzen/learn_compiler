# Research: sources/gcc/gcc/testsuite/gcc.dg/vmx/insert.c

## Purpose
- Exercises `vec_insert` across byte, short, int, and float VMX vector families.
- The source verifies that scalar insertion lands in the requested lane and preserves the untouched lanes.

## Important APIs and Data Structures
- Seven sample vectors cover unsigned/signed bytes, unsigned/signed shorts, unsigned/signed ints, and floats.
- The key APIs are `vec_insert`, `vec_all_eq`, and `check()`.

## Control Flow
- `test()` applies one insertion per vector family and immediately compares the result against a literal expected vector.
- The chosen lane indices hit different element widths and both signed and unsigned scalar conversions.

## Dependencies
- Includes `harness.h`, which supplies `check()` and a generated `main()` wrapper around `test()`.

## Integration Points
- This integrates with VMX scalar-to-vector insertion builtins and per-type overload resolution.
- It forms the non-VSX baseline that `insert-vsx.c` extends to 64-bit lanes.

## Risks
- Only one lane index is tested per family, so other positions rely on separate coverage.
- Boolean and pixel insertion are not covered here.

## Test and Build Signals
- `harness.h` supplies `main()` and `check()`, so a clean run is defined by zero `fail ...` prints and no final `abort()`.
- Each `vec_all_eq` comparison gives a concrete expected post-insertion vector.

# Research: sources/gcc/gcc/testsuite/gcc.dg/vmx/extract.c

## Purpose
- Exercises `vec_extract` over the classic VMX element families: unsigned/signed byte, unsigned/signed short, unsigned/signed int, and float.
- The regression focus is lane addressing and type-correct scalar extraction.

## Important APIs and Data Structures
- The file builds one sample vector per supported family and calls `vec_extract` with representative lane indices.
- `check()` from `harness.h` validates the returned scalar for each case.

## Control Flow
- `test()` is a straight sequence of vector literal creation followed by seven scalar extraction checks.
- Each lane selection is chosen to exercise a different element width or sign interpretation.

## Dependencies
- Includes `harness.h`, which supplies `check()` and a generated `main()` wrapper around `test()`.

## Integration Points
- This source integrates with the VMX builtin overloads for `vec_extract` and scalar result typing.
- It provides the non-VSX baseline that `extract-vsx.c` extends to 64-bit lanes.

## Risks
- The file checks only one lane per type family, so a lane-numbering bug that affects only other positions could evade it.
- Boolean and pixel vector extraction are not covered here.

## Test and Build Signals
- `harness.h` supplies `main()` and `check()`, so a clean run is defined by zero `fail ...` prints and no final `abort()`.
- A passing run must satisfy all seven explicit scalar comparisons.

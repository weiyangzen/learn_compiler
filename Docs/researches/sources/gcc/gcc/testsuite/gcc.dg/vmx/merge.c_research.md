# Research: sources/gcc/gcc/testsuite/gcc.dg/vmx/merge.c

## Purpose
- Covers `vec_mergeh` and `vec_mergel` across byte, short, int, and float VMX families.
- The purpose is to verify that high-lane and low-lane interleaving preserve the expected element ordering for each width.

## Important APIs and Data Structures
- Input vectors are defined for unsigned and signed bytes, unsigned and signed shorts, unsigned and signed ints, and floats.
- The key APIs are `vec_mergeh`, `vec_mergel`, `vec_all_eq`, and `check()`.

## Control Flow
- `test()` computes high and low merges for every family and checks them against explicit expected vectors that show the interleaving pattern.
- The data patterns are chosen to make element origin obvious from the final merged result.

## Dependencies
- Includes `harness.h`, which supplies `check()` and a generated `main()` wrapper around `test()`.

## Integration Points
- This integrates with VMX lane-order semantics and per-type overload resolution for the merge intrinsics.
- It is the non-VSX baseline that `merge-vsx.c` builds on.

## Risks
- Only one input pattern per family is used.
- Pixel and boolean vector merges are not included in this source.

## Test and Build Signals
- `harness.h` supplies `main()` and `check()`, so a clean run is defined by zero `fail ...` prints and no final `abort()`.
- Fourteen whole-vector comparisons cover both high and low merges across all listed families.

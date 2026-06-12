# Research: sources/gcc/gcc/testsuite/gcc.dg/vmx/merge-vsx.c

## Purpose
- Verifies `vec_mergeh` and `vec_mergel` for VSX two-lane integer and double vectors, while also rechecking the four-lane unsigned, signed, and float cases in the same source.
- The test ensures merge semantics remain consistent as lane width grows to 64 bits.

## Important APIs and Data Structures
- Helper predicates compare `vector long long` and `vector double` lane-wise.
- The core APIs are `vec_mergeh`, `vec_mergel`, `vec_all_eq`, and the helper comparators.

## Control Flow
- `test()` builds input vectors, performs both high and low merges for every family, and compares the results against explicit expected vectors.
- The expected VSX outputs show the two-lane interleaving pattern, while the 32-bit and float cases mirror the classic VMX behavior.

## Dependencies
- Includes `harness.h`, which supplies `check()` and a generated `main()` wrapper around `test()`.

## Integration Points
- This file integrates with VSX merge lowering and lane-order semantics across mixed vector families.
- It extends the pure VMX coverage in `merge.c` to the 64-bit-lane VSX domain.

## Risks
- Only one pair of input vectors per family is checked.
- Unsupported platforms are excluded via directives, so the test intentionally targets the VSX-capable subset.

## Test and Build Signals
- `harness.h` supplies `main()` and `check()`, so a clean run is defined by zero `fail ...` prints and no final `abort()`.
- The file requires `powerpc_vsx`, compiles with `-mvsx`, and uses ten labeled checks.
- The test is gated on VSX-capable targets and is intended to run with `-mvsx` enabled.

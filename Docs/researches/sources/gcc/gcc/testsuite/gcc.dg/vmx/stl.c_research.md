# Research: sources/gcc/gcc/testsuite/gcc.dg/vmx/stl.c

## Purpose
This file tests `vec_stl` whole-vector stores across the standard VMX vector families by comparing the stored scalar arrays against expected lane values.

## Important APIs/data structures
- Uses the same destination-array structure and checker pattern as `st.c`.
- Source vectors cover unsigned/signed integers at byte, halfword, and word widths, plus booleans, pixels, and floats.
- The builtin under test is `vec_stl` instead of `vec_st`.

## Control flow
- `test()` initializes the source vectors and stores each to its aligned destination array.
- `check_arrays()` iterates across the destination arrays and validates every scalar lane.

## Dependencies
- Depends on VMX store support for `vec_stl`.
- Uses `harness.h` for assertions.

## Integration points
- Serves as sibling coverage for `st.c`, ensuring both store builtin families produce the same observable memory layout on these types.

## Risks
- Only offset-zero aligned cases are tested.
- It assumes the scalar memory view of vector booleans and pixels matches the constants used in the checker.

## Test/build signals
- Runtime array scans after `vec_stl` invocations.
- Failure would indicate incorrect lowering or memory layout.

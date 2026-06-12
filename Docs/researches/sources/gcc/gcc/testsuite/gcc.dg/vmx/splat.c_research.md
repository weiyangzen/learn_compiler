# Research: sources/gcc/gcc/testsuite/gcc.dg/vmx/splat.c

## Purpose
This runtime VMX test checks `vec_splat` broadcasting for core byte, halfword, word, and float vector types.

## Important APIs/data structures
- Source vectors span `vector unsigned/signed char`, `vector unsigned/signed short`, `vector unsigned/signed int`, and `vector float`.
- `vec_splat` is invoked with constant indices chosen to hit different lane positions.
- Expected vectors are explicit repeated-lane constants for each source type.

## Control flow
- `test()` initializes source, result, and expected vectors.
- Each source vector is splatted once.
- Each result is compared with `vec_all_eq`.

## Dependencies
- VMX splat builtin support.
- `harness.h` for `check`.

## Integration points
- Acts as baseline splat coverage for classic VMX types.
- Complements `splat-vsx.c`, which extends the concept to VSX-only types.

## Risks
- Uses only constant indices; variable-index splat issues would not be caught here.
- The test checks representative types but not booleans or pixels.

## Test/build signals
- Harness-driven runtime equality checks after each `vec_splat` call.

# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls-vlmax/perm_run-1.c

## Purpose
This runtime harness validates the semantics of `perm-1.c`: every lane should become source lane `1` from the first vector. It exercises that rule across 31 integer and floating-point vector types.

## Important APIs/Data Structures
It reuses `perm.h` macros and source-includes `perm-1.c`, bringing in generated `permute_TYPE` functions. `INIT_PERMUTE` builds affine input sequences, and `CHECK_PERMUTE_SINGLE` asserts every output lane equals the expected scalar value derived from lane `1`.

## Control Flow
`main` repeatedly initializes inputs for one vector type, calls `permute_TYPE`, and invokes `CHECK_PERMUTE_SINGLE`. The scalar expectation changes per type because the affine initialization parameters differ.

## Dependencies
Direct dependencies are `perm-1.c`, `perm.h`, GCC vector extensions, and `__builtin_abort`. DejaGNU runs it under RVV with `-mrvv-vector-bits=zvl -O3`, while `main` is forced to `optimize(0)` to keep the harness logic straightforward.

## Integration Points
This file pairs with `perm-1.c` to provide semantic validation for the constant-immediate gather case. It ensures the backend not only emits the intended instruction class but also returns the correct repeated-lane value.

## Risks
Because the implementation is source-included, any accidental interaction between the harness and generated helpers would be in the same translation unit, though that is normal in GCC tests. Floating-point equality is exact but safe because the permutation does not alter values numerically.

## Test/Build Signals
The file is a `dg-do run` test. A pass means all 31 permute helpers return vectors whose every lane equals the affine value at source index `1`.

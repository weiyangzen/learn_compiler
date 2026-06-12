# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls-vlmax/perm_run-4.c

## Purpose
This runtime test validates reverse-order permutations from `perm-4.c` across 31 vector types. It checks the semantic contract that every output vector is the first input vector read backward.

## Important APIs/Data Structures
It includes `perm-4.c`, reuses all vector typedefs from `perm.h`, and relies on `INIT_PERMUTE` and `CHECK_PERMUTE_REVERSE`. The generated helpers are `permute_TYPE` functions for signed integer and floating-point vectors.

## Control Flow
`main` repeatedly initializes affine source vectors, calls one `permute_TYPE` helper, and uses `CHECK_PERMUTE_REVERSE` to compare each result lane against `in1[NUNITS - 1 - i]`. The second input vector is initialized but semantically unused by the reverse mask.

## Dependencies
The file depends on `perm-4.c`, `perm.h`, GCC vector support, and RVV runtime execution with `-mrvv-vector-bits=zvl -O3`.

## Integration Points
This is the semantic twin of the compile-only reverse-permutation test. It confirms that the complex index-generation and gather lowering validated by `perm-4.c` still return the expected reversed values.

## Risks
The test assumes the reverse permutation references only the first input vector, so it would not catch bugs involving unintended second-input consumption unless that changed the final values. The runtime harness does not check assembly strategy.

## Test/Build Signals
The file passes when every generated reverse permutation returns `values1` in descending lane order. Any deviation aborts at the first bad element.

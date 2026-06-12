# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls-vlmax/perm_run-2.c

## Purpose
This runtime test validates the constant-lane-31 permutation from `perm-2.c`. It checks that every output lane equals the affine-sequence value found at index `31`.

## Important APIs/Data Structures
It includes `perm-2.c` and uses `INIT_PERMUTE` plus `CHECK_PERMUTE_SINGLE` from `perm.h`. The covered types are exactly the seven compile-time instances from `perm-2.c`.

## Control Flow
`main` iterates manually over the supported vector types, initializes input vectors with type-specific affine formulas, calls `permute_TYPE`, and verifies that every lane of the result equals the source element at logical lane `31`.

## Dependencies
The test depends on `perm-2.c`, `perm.h`, GCC vector extensions, and RVV runtime support. The harness is built with `-O3` but the `main` function is annotated `optimize(0)`.

## Integration Points
This is the semantic counterpart to the assembler-oriented `perm-2.c` test. Together they validate both value selection and immediate-gather lowering for the constant-31 case.

## Risks
Coverage is intentionally limited to vector lengths where lane `31` exists. A backend bug that affected only smaller vectors or only second-input indexing would not be observable here.

## Test/Build Signals
The file passes when all seven generated permutation helpers produce uniform output vectors equal to the affine value at source index `31`. Any mismatch aborts the program.

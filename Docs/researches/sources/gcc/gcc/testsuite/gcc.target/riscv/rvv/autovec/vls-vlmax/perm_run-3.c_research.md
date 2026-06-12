# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls-vlmax/perm_run-3.c

## Purpose
This runtime harness checks the value-level behavior for the large constant-index permutation tested in `perm-3.c`. It confirms that lane `55` is selected for every output element.

## Important APIs/Data Structures
The file source-includes `perm-3.c` and uses `INIT_PERMUTE` and `CHECK_PERMUTE_SINGLE` from `perm.h`. The covered types are `vnx64qi`, `vnx128qi`, and `vnx64hi`.

## Control Flow
`main` initializes each input pair with an affine sequence, calls the matching `permute_TYPE` helper, and checks that every output lane equals the scalar value at source index `55`. Failures terminate immediately.

## Dependencies
Dependencies are `perm-3.c`, `perm.h`, GCC vector indexing semantics, and RVV runtime support with `-mrvv-vector-bits=zvl -O3`.

## Integration Points
This file supplies semantic assurance for the same cases where `perm-3.c` demands `vrgather.vx` code generation. It confirms that choosing register-based gather still yields the correct repeated-lane result.

## Risks
Only three vector types are covered because they need sufficient lane count for index `55`. The semantic check does not verify that register-based gather was used; that remains the role of the compile-only companion.

## Test/Build Signals
The test passes if all three permutations produce a uniform vector equal to source lane `55`. Any lane mismatch calls `__builtin_abort`.

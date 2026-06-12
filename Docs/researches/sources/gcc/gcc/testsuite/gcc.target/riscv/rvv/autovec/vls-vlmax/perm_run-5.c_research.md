# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls-vlmax/perm_run-5.c

## Purpose
This runtime test validates `__builtin_shuffle` with explicit runtime masks from `perm-5.c`. Its masks are chosen to reverse the first input vector for many element types and vector widths.

## Important APIs/Data Structures
It includes `perm-5.c` and defines local `MASK_*` and `INIT_MASK` macros that build reverse-order mask vectors. It uses `INIT_PERMUTE` from `perm.h` to build inputs and `CHECK_PERMUTE_REVERSE` to validate results.

## Control Flow
`main` initializes an input pair and a typed mask vector for each case, calls the appropriate `permute_TYPE` helper, and checks that the output equals the first input vector reversed. Float cases reuse integer mask vectors as required by `perm-5.c`.

## Dependencies
Dependencies include `perm-5.c`, `perm.h`, GCC vector builtins, and RVV runtime support. The harness uses `optimize(0)` on `main` to keep the checking logic simple.

## Integration Points
This file is the semantic partner to the compile-only variable-mask gather test in `perm-5.c`. It proves that the runtime mask vectors drive the expected reverse permutation across all generated helpers.

## Risks
The local macro parameter is misspelled as `NUNTIS`, but it is used consistently and does not affect expansion. Because the same mask pattern is reused conceptually across many types, a shared-generation bug could impact many cases at once.

## Test/Build Signals
It is a `dg-do run` test under RVV. Success means every helper permutes `values1` into exact reverse order using the supplied mask vector.

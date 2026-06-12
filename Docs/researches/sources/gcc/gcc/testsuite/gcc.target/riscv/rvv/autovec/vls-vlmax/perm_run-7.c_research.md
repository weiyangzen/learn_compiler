# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls-vlmax/perm_run-7.c

## Purpose
This runtime test validates two-input dynamic-mask shuffles from `perm-7.c`. Its masks interleave elements by selecting even-indexed lanes from the first input first, then wrapping into the second input once the first vector is exhausted.

## Important APIs/Data Structures
It includes `perm-7.c`, defines recursive `MASK_*` macros that expand to `0, 2, 4, ...`, and uses `INIT_MASK` to build typed mask vectors. `CHECK_PERMUTE_DOUBLE` from `perm.h` validates whether each destination lane maps to `in1[new_index]` or `in2[new_index % NUNITS]`.

## Control Flow
`main` initializes input vectors and a mask vector per type, calls `permute_TYPE`, and then uses `CHECK_PERMUTE_DOUBLE` to verify the cross-vector doubled-index mapping. Floating-point cases use integer mask vectors, matching the signatures from `perm-7.c`.

## Dependencies
The file depends on `perm-7.c`, `perm.h`, GCC's `__builtin_shuffle` mask semantics, and RVV runtime execution. `main` is marked `optimize(0)`.

## Integration Points
This is the semantic companion to the compile-only masked-gather test in `perm-7.c`. It checks that the supplied mask really drives the intended data movement across both source vectors.

## Risks
The test exercises one specific dynamic-mask family rather than arbitrary mask contents. Because the validation logic branches on `new_index < NUNITS`, mistakes in cross-vector boundary handling are the main class of bug it is designed to expose.

## Test/Build Signals
The file is successful when every generated shuffle helper satisfies `CHECK_PERMUTE_DOUBLE` for all lanes and types. Any bad lane causes `__builtin_abort`.

# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls-vlmax/perm-5.c

## Purpose
This compile-only test checks variable-mask permutation lowering through `__builtin_shuffle` when the mask vector is supplied at runtime. It exercises reverse-index selection over many vector types and expects vector-vector gather lowering.

## Important APIs/Data Structures
`PERMUTE` generates `permute_TYPE` functions that accept two source vectors, a mask vector, and an output pointer. Integer vectors use same-typed masks, while floating-point vectors use integer mask vectors such as `vnx2si` for `vnx2sf` and `vnx2di` for `vnx2df`.

## Control Flow
Each generated function computes `TYPE v = __builtin_shuffle(values1, values1, mask)` and stores it to `out`. The dejagnu check only inspects assembly and requires 31 `vrgather.vv` instructions.

## Dependencies
The file depends on `perm.h` for vector typedefs and on GCC's `__builtin_shuffle` semantics for mask-vector indexing. It is compiled for RV64GCV and uses `noipa` to preserve stable codegen.

## Integration Points
This test complements the constant-mask `__builtin_shufflevector` cases by verifying dynamic mask handling. `perm_run-5.c` provides the corresponding semantic validation with explicit reverse-order masks.

## Risks
Because both data sources passed to `__builtin_shuffle` are `values1`, the test is specifically about in-vector permutation rather than cross-vector merges. The fixed assembler count can become outdated if the backend starts recognizing a different but equivalent idiom.

## Test/Build Signals
The file passes when compilation succeeds and `scan-assembler-times` finds 31 `vrgather.vv` instructions. There is no runtime execution in this source.

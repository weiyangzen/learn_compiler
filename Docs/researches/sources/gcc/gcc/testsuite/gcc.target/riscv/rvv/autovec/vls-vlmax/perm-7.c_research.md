# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls-vlmax/perm-7.c

## Purpose
This file tests variable-mask, two-input shuffles that should lower to masked vector gathers. It is a compile-only regression for `__builtin_shuffle(values1, values2, mask)` across a broad set of vector types.

## Important APIs/Data Structures
`PERMUTE` generates functions taking `values1`, `values2`, a mask vector, and an output pointer. Type coverage mirrors `perm-5.c`, including float vectors with integer mask types.

## Control Flow
Each generated function performs a two-input shuffle using the supplied mask and stores the result. The only verification is an assembly scan requiring 31 `vrgather.vv` instructions with `v0.t`, indicating masked gather lowering.

## Dependencies
The file depends on `perm.h`, GCC vector builtins, and RV64GCV compilation. `noipa` is again used to reduce optimizer interference with the expected instruction pattern.

## Integration Points
`perm_run-7.c` is the runtime counterpart that feeds masks selecting alternating lanes from both input vectors. This compile test focuses specifically on whether the backend uses the masked gather idiom rather than some other permutation sequence.

## Risks
The requirement for `v0.t` makes this test highly specific to one lowering strategy. If mask handling is reimplemented with equivalent semantics but a different predicate setup, the scan can fail without a true correctness regression.

## Test/Build Signals
The file is successful when the compiler emits 31 matches for `vrgather.vv ... , v0.t`. It does not execute any runtime checks itself.

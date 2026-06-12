# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls-vlmax/perm-4.c

## Purpose
This compile-only test validates reverse-order shuffles across many fixed-length vector types. It specifically checks that the backend synthesizes reverse indices with RVV gather plus subtract patterns instead of miscompiling them.

## Important APIs/Data Structures
`MASK_*` macros expand to descending indices within the first input vector, and `PERMUTE` generates 31 `permute_TYPE` functions using `__builtin_shufflevector`. The type coverage matches `perm-1.c`, spanning signed integer and floating-point vectors from 2 to 128 bytes.

## Control Flow
Each generated function computes a reverse permutation and stores it via `out`. The assembler checks then verify a mixed lowering: `vrgather.vv`, `vrgatherei16.vv`, `vrsub.vi`, and `vrsub.vx` occur in specific counts.

## Dependencies
The file depends on `perm.h`, RV64GCV compilation, and GCC's vector shuffle builtin. `noipa` is used to keep generated functions visible and stable for instruction counting.

## Integration Points
This is the codegen half of the reverse-permutation test pair, with `perm_run-4.c` checking values at runtime. It is important because reverse order often stresses index-generation logic more than repeated-lane gathers do.

## Risks
The exact instruction mix is highly backend-specific, so the test can fail after legal implementation changes. The split between `vrgather.vv` and `vrgatherei16.vv` reflects lane-width-driven selection and is easy to disturb with unrelated codegen work.

## Test/Build Signals
The build signal is the set of four assembler count checks: 19 `vrgather.vv`, 12 `vrgatherei16.vv`, 24 `vrsub.vi`, and 7 `vrsub.vx`. There is no runtime path in this file.

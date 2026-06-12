# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls-vlmax/merge_run-7.c

## Purpose
This is the smallest merge runtime test in the listed set. It validates that `merge-7.c` still performs the expected alternating-lane merge for two-lane byte vectors.

## Important APIs/Data Structures
The only vector types are `vnx2qi` and `vnx2uqi`. The test calls opaque helpers `merge0` and `merge1`, each receiving two source vectors and an output pointer.

## Control Flow
`main` initializes one signed and one unsigned case, calls the helper, then checks both lanes against hard-coded expected results. Any mismatch triggers `__builtin_abort`.

## Dependencies
The real merge implementations come from the included but unlisted `merge-7.c`. The file also depends on GCC vector support and dejagnu execution directives for RVV.

## Integration Points
This file acts as a minimal semantic smoke test for merge lowering. It sits at the extreme low end of vector width coverage and complements the broader merge runtime suite.

## Risks
The test covers only byte vectors, so it cannot detect element-size-specific bugs outside this narrow case. Because the implementation source is out of scope, only the contract at the call boundary is documented here.

## Test/Build Signals
It is a `dg-do run` test with `-O3 -mrvv-vector-bits=zvl`. Success requires both signed and unsigned two-lane outputs to match the expected alternating merge.

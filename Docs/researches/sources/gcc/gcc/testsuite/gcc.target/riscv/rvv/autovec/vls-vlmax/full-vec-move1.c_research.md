# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls-vlmax/full-vec-move1.c

## Purpose
Checks full-register move lowering for a fixed-length vector copy on RV64GCV with Zvl128b. The test guards against using an undersized whole-register load sequence when the vector object spans more than one minimal register group.

## Important APIs/Data Structures
Important pieces are the vector typedef `V`, the external scalar sink `test_element`, and the copy expression `V res = v`. The file relies on GNU vector indexing syntax to initialize and consume every lane.

## Control Flow
`main` initializes every element of a 128-byte vector, copies it into `res`, and then iterates over the copied vector while calling `test_element` on each lane so the copy cannot be optimized away. DejaGnu finally checks that the backend emits one `vl[1248]re16.v` style whole-register load and no plain `vl[1248]r.v`.

## Dependencies
Headers/includes: `stdint-gcc.h`. Key test options: `-std=c99 -O3 -march=rv64gcv_zvl128b -mabi=lp64d -fno-vect-cost-model -mrvv-vector-bits=zvl`.

## Integration Points
This file integrates GCC's vector copy semantics with the RVV whole-register load/store backend and uses DejaGnu scan-not/scan-times assertions to encode the intended lowering.

## Risks
It is a backend policy test more than a semantic test. A legal change in whole-register move strategy could require updating the mnemonic expectations without implying a bug.

## Test/Build Signals
Test mode is `compile`. DejaGnu options: `-std=c99 -O3 -march=rv64gcv_zvl128b -mabi=lp64d -fno-vect-cost-model -mrvv-vector-bits=zvl`. Scan/build signals: No explicit dg-final scan appears in the file.

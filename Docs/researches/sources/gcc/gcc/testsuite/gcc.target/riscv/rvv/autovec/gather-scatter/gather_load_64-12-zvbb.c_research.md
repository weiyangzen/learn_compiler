# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/gather-scatter/gather_load_64-12-zvbb.c

## Purpose
Compile-only stress test for paired gather loads that update `y[i * 2]` and `y[i * 2 + 1]` from independently indexed source elements, covering 88 data/index-type combinations. The `-zvbb` variant also checks widening-shift code generation with `vwsll.vi` and relaxes the target to non-`riscv_abi_e` configurations.

## Important APIs/Data Structures
`TEST_LOOP(DATA_TYPE, INDEX_TYPE)` creates one kernel per element/index pairing, and the file enumerates 88 explicit instantiations spanning signed and unsigned 8/16/32/64-bit indices plus integer and floating-point payloads. The file does not use `INDEX8`-style aliases; it either passes `INDEX_TYPE` explicitly through the macro or works directly with pointer operands.

## Control Flow
Each kernel iterates 100 times and performs two indexed source loads per trip, writing different addends (`+1` and `+2`) into adjacent even/odd destination slots. That shape forces the vectorizer to reason about widened offsets and paired lane updates rather than a single scalar recurrence.

## Dependencies
Depends on `stdint-gcc.h`, compile-mode `dg` directives, and `-fno-vect-cost-model -fdump-tree-vect-details -mrvv-max-lmul=m4` to bias vectorization on RVV targets and expose internal dump state.

## Integration Points
This file broadens the gather-scatter suite from one-index-family kernels to a combinatorial matrix, so it acts as a regression fence around offset extension, mixed-type legality, and RVV gather lowering breadth.

## Risks
Because it asserts a large number of vectorized kernels, it is sensitive to any target gate that disables only a subset of type pairs. The file is also expensive to compile and strongly tied to current internal dump spellings.

## Test/Build Signals
`/* { dg-do compile { target { ! riscv_abi_e } } } */`. It expects vectorized-loop counts of 80, 88; expects the vectorizer dump to contain `.MASK_LEN_GATHER_LOAD`; forbids fallback `.GATHER_LOAD` / `.MASK_GATHER_LOAD` dump nodes; requires assembler matches `"vwsll.vi"`.

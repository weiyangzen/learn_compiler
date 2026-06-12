# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/gather-scatter/mask_gather_load_32-11.c

## Purpose
Compile-only stress test for masked paired gathers where two indexed updates per iteration are guarded independently by `cond[i * 2]` and `cond[i * 2 + 1]`, spanning 88 data/index-type combinations.

## Important APIs/Data Structures
`TEST_LOOP(DATA_TYPE, INDEX_TYPE)` emits one kernel per payload/index pairing and threads both the index array and a same-typed condition array through the loop. The file enumerates all signed/unsigned 8/16/32/64-bit index families against integer and floating payloads.

## Control Flow
Each kernel iterates 100 times, evaluates two mask bits, and conditionally performs the even-slot and odd-slot gather/update operations. This forces GCC to combine predication, offset extension, and mixed-type legality within one vectorizable loop shape.

## Dependencies
Depends on `stdint-gcc.h`, compile-mode `dg` directives, and `-march=rv32gcv_zvfh -mabi=ilp32d  -fno-vect-cost-model -fdump-tree-vect-details`. The variant-specific options disable some heuristics so the vectorizer dump remains stable enough to scan.

## Integration Points
The file is the masked counterpart of the large paired-gather matrix and therefore guards a high-value integration point: predicated gather recognition with widened offsets on RVV targets.

## Risks
This is one of the most brittle files in the set because it fixes both the number of vectorized kernels and several negative assembler expectations. A legal implementation that changes predication sequencing or mnemonic choice can still trip the test.

## Test/Build Signals
`/* { dg-do compile } */`. It expects vectorized-loop counts of 88; expects the vectorizer dump to contain `.MASK_LEN_GATHER_LOAD`; forbids fallback `.GATHER_LOAD` / `.MASK_GATHER_LOAD` dump nodes; forbids assembler matches `"vluxei64\.v"`, `"vsuxei64\.v"`.

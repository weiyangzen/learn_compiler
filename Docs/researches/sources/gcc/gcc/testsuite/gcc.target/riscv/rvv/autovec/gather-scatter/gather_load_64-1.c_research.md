# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/gather-scatter/gather_load_64-1.c

## Purpose
Compile-only RVV autovectorization test for a canonical gather-add loop, `dest[i] += src[indices[i]]`, across 11 scalar element types.

## Important APIs/Data Structures
`TEST_LOOP(DATA_TYPE, BITS)` emits `f_<type>` kernels with `restrict` pointers, and `TEST_ALL(TEST_LOOP)` expands them over integers, `_Float16`, `float`, and `double`. It defines four logical index families, `INDEX8=uint8_t`, `INDEX16=uint16_t`, `INDEX32=uint32_t`, `INDEX64=uint64_t`, so each kernel can match element width to a concrete scalar index type.

## Control Flow
Each generated function executes one counted loop of 128 iterations and performs one indexed source load plus one accumulation into the destination lane on every trip. The loop body is intentionally simple so failures point at vectorizer pattern recognition rather than user logic.

## Dependencies
Depends on `stdint-gcc.h`, GCC testsuite `dg` directives, and `-fdump-tree-vect-details` for post-pass inspection. The target options pin the ISA/ABI to `-march=rv64gcv_zvfh -mabi=lp64d  -fdump-tree-vect-details`.

## Integration Points
This file feeds the RISC-V RVV `gather-scatter` testsuite lane and validates cooperation between the tree vectorizer and RVV lowering. It is an integration point between generic loop vectorization and target-specific gather instruction selection.

## Risks
The test is tightly coupled to current dump node names and instruction selection strategy, so a semantically-correct refactor in GCC internals can still break it. Coverage is limited to in-bounds indices, no aliasing, and a single loop shape.

## Test/Build Signals
`/* { dg-do compile } */`. It expects vectorized-loop counts of 11; expects the vectorizer dump to contain `.MASK_LEN_GATHER_LOAD`; forbids fallback `.GATHER_LOAD` / `.MASK_GATHER_LOAD` dump nodes.

# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/gather-scatter/scatter_store_32-10.c

## Purpose
Compile-only RVV autovectorization test for a canonical scatter store loop, `dest[indices[i]] = src[i] + 1`, over 11 scalar element types.

## Important APIs/Data Structures
`TEST_LOOP(DATA_TYPE, BITS)` emits `f_<type>` kernels with `restrict` pointers, and `TEST_ALL(TEST_LOOP)` instantiates them for integer and floating payloads. It defines a single shared index family, `INDEX64=int64_t`, and instantiates all kernels against 64-bit indices regardless of element type.

## Control Flow
Each generated function runs one 128-iteration counted loop and performs one source read plus one indexed destination write per trip. The loop has no reductions or cross-iteration dependencies, so the file isolates scatter recognition and lowering.

## Dependencies
Depends on `stdint-gcc.h`, compile-mode `dg` directives, and `-march=rv32gcv_zvfh -mabi=ilp32d  -fdump-tree-vect-details` to keep the tree vectorizer dump available for checking.

## Integration Points
The file sits beside the gather tests and validates the complementary RVV lowering path for indexed stores. It links front-end loop form, tree vectorization, and RVV scatter instruction selection.

## Risks
Scatter legality and cost modeling can change independently from gather handling, so this file may fail after backend refactors that do not affect user-visible correctness. It also assumes all indices are in range and does not probe repeated-index collision semantics.

## Test/Build Signals
`/* { dg-do compile } */`. It expects vectorized-loop counts of 11; expects the vectorizer dump to contain `.MASK_LEN_SCATTER_STORE`; forbids fallback `.SCATTER_STORE` / `.MASK_SCATTER_STORE` dump nodes.

# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/gather-scatter/gather_load_64-11.c

## Purpose
Compile-only RVV autovectorization test for pointer-based gathers where each iteration dereferences `*src[i]` and accumulates into `dest[i]`.

## Important APIs/Data Structures
The `TEST_LOOP(DATA_TYPE)` macro emits 11 `f_<type>` kernels that accept a destination vector and an array of scalar pointers. `TEST_ALL(TEST_LOOP)` stresses the same pattern over signed, unsigned, half, single, and double-precision data.

## Control Flow
Every generated kernel runs a single 128-iteration loop, loads a pointer from `src[i]`, dereferences it, and adds the pointed-to scalar into `dest[i]`. The extra pointer indirection distinguishes this file from index-array gather tests.

## Dependencies
Depends on `stdint-gcc.h`, `dg-do compile`, and `-march=rv64gcv_zvfh -mabi=lp64d  -fdump-tree-vect-details` to expose RVV vectorizer decisions through the tree dump.

## Integration Points
The file exercises a more alias-sensitive gather path than integer-offset tests and checks whether RVV lowering still recognizes a legal length-masked gather form after pointer dereference normalization.

## Risks
Pointer provenance and alias assumptions are more fragile here than in plain index tests, so backend or middle-end changes around alias analysis may affect vectorization. The test still models only uniform trip counts and valid pointers.

## Test/Build Signals
`/* { dg-do compile } */`. It expects vectorized-loop counts of 11; expects the vectorizer dump to contain `.MASK_LEN_GATHER_LOAD`; forbids fallback `.GATHER_LOAD` / `.MASK_GATHER_LOAD` dump nodes.

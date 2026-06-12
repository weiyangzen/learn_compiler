# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/gather-scatter/mask_scatter_store_32-1.c

## Purpose
Compile-only RVV autovectorization test for masked scatter stores where `cond[i]` guards `dest[indices[i]] = src[i] + 1` across 11 scalar element types.

## Important APIs/Data Structures
`TEST_LOOP(DATA_TYPE, BITS)` creates `f_<type>` kernels with destination, source, index, and condition arrays, and `TEST_ALL(TEST_LOOP)` expands them over integer and floating payloads. It defines four logical index families, `INDEX8=uint8_t`, `INDEX16=uint16_t`, `INDEX32=uint32_t`, `INDEX64=uint64_t`, so each kernel can match element width to a concrete scalar index type.

## Control Flow
Each generated kernel executes one 128-iteration loop, branches on the per-lane condition, and only writes the indexed destination when the predicate is true. That shape stresses masked scatter recognition rather than generic scalar if-conversion.

## Dependencies
Depends on `stdint-gcc.h`, compile-mode `dg` directives, and `-march=rv32gcv_zvfh -mabi=ilp32d  -fdump-tree-vect-details` for RVV-specific dump inspection.

## Integration Points
This file is the predicated store counterpart to the masked gather tests and checks that GCC keeps the predicate attached all the way to the RVV masked scatter lowering path.

## Risks
Masked stores are sensitive to if-conversion, scheduling, and lane-suppression rules, so backend and middle-end tuning can change the observable dump shape. The test also does not explore duplicate indices or partially overlapping destinations.

## Test/Build Signals
`/* { dg-do compile } */`. It expects vectorized-loop counts of 11; expects the vectorizer dump to contain `.MASK_LEN_SCATTER_STORE`; forbids fallback `.SCATTER_STORE` / `.MASK_SCATTER_STORE` dump nodes.

# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/gather-scatter/mask_gather_load_32-1.c

## Purpose
Compile-only RVV autovectorization test for masked gather-add loops where `cond[i]` guards `dest[i] += src[indices[i]]` across 11 scalar element types.

## Important APIs/Data Structures
`TEST_LOOP(DATA_TYPE, BITS)` emits `f_<type>` kernels that accept destination, source, index, and condition arrays, while `TEST_ALL(TEST_LOOP)` covers integer and floating payloads. It defines four logical index families, `INDEX8=uint8_t`, `INDEX16=uint16_t`, `INDEX32=uint32_t`, `INDEX64=uint64_t`, so each kernel can match element width to a concrete scalar index type.

## Control Flow
Each generated kernel performs one 128-iteration loop with a per-lane branch on `cond[i]`. Only active lanes execute the indexed load and accumulation, so the vectorizer must keep mask semantics while still selecting a gather pattern.

## Dependencies
Depends on `stdint-gcc.h`, compile-mode `dg` directives, and `-march=rv32gcv_zvfh -mabi=ilp32d  -fno-schedule-insns -fdump-tree-vect-details`. The file uses the vectorizer dump as its primary observable artifact.

## Integration Points
This file connects scalar `if`-guarded loops to the RVV masked gather lowering path, verifying that GCC can preserve predicate semantics without falling back to a non-length-masked internal representation.

## Risks
Masked vectorization is often schedule- and legality-sensitive, so even benign changes in if-conversion or predication heuristics may perturb this test. Like the unmasked cases, it does not cover aliasing, out-of-range indices, or NaN-sensitive accumulation behavior.

## Test/Build Signals
`/* { dg-do compile } */`. It expects vectorized-loop counts of 11; expects the vectorizer dump to contain `.MASK_LEN_GATHER_LOAD`; forbids fallback `.GATHER_LOAD` / `.MASK_GATHER_LOAD` dump nodes.

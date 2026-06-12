# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/struct/mask_struct_store_run-2.c

## Purpose
This file is the runtime checker for the masked segmented-store variant that replicates one computed value into 3 interleaved destination fields when the mask is true.

## Important APIs/Data Structures
It includes the matching compile source and redefines `TEST_LOOP` as a harness over `out`, `in`, and `mask` arrays with `N = 100`. The generated function family consumes a `bias` literal in addition to the arrays and trip count.

## Control Flow
The harness initializes the mask pattern, source array, and an already-populated output buffer. It calls the generated store function, then checks every interleaved destination slot against either the replicated biased value or the untouched prefill value.

## Dependencies
Its local dependency is the matching compile file `mask_struct_store-2.c`, which contributes the generated typed `NAME##_<field-count>` functions and the `TEST` expansion. It also relies on the `riscv_v` run target.

## Integration Points
This runtime harness is the semantic partner of the compile-only store regression. The compile source proves segmented-store selection; this file proves that the replicated writes and mask behavior are correct.

## Risks
Because the expected value is cast back through the source type in the harness, narrow and floating-point cases are sensitive to C conversion rules. The test also assumes the mask-false path leaves all preinitialized interleaved slots unchanged.

## Test/Build Signals
Key signals are `dg-do run { target { riscv_v`, `-mrvv-vector-bits=scalable -fno-vect-cost-model`. Runtime success is a clean exit; any wrong slot triggers `__builtin_abort()`.

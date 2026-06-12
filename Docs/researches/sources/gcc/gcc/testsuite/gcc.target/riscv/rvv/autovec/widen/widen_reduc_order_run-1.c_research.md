# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/widen/widen_reduc_order_run-1.c
## Purpose
This file is a runtime validator for the ordered widening reduction kernels from the matching `widen_reduc_order-*` source. It preserves loop-carried state and a memory clobber in the scalar reference path so the result comparison checks the exact source-order accumulation semantics expected from the tested kernel.

## Important APIs/Data Structures
The primary code dependency is the textual inclusion of `widen_reduc_order-1.c`, which provides the function family under test. `RUN` is the key local macro: it fills a source array, accumulates a scalar reference result in lockstep, then compares that reference with the return value of the generated reduction function. `TEST_ALL(RUN)` from the included source expands the runtime checks across all instantiated type combinations. `__builtin_abort` is used as the failure API for reduction mismatches; non-reduction variants rely on `<assert.h>` assertions instead.

## Control Flow
`main` expands the macro-driven test matrix sequentially, so every instantiated type pair is executed in one process. For each type pair, the driver first computes the scalar reference sum while populating the input array, then calls the included reduction function and compares the returned scalar with the reference value. The inline `asm volatile("" ::: "memory")` acts as a barrier in the reference loop to keep the runtime comparison grounded in the intended sequential accumulation path. Any failed assertion or explicit abort terminates the program and fails the DejaGNU run.

## Dependencies
The DejaGNU driver line is `/* { dg-do run { target { riscv_v } } } */`. Key test options or gating are carried by `/* { dg-additional-options "-mrvv-vector-bits=scalable -fno-vect-cost-model" } */`. Source-level dependencies are the included headers `"widen_reduc_order-1.c"`. The included numbered source file is part of this work item, so the runtime driver is tightly coupled to a visible scalar implementation rather than to an opaque external helper.

## Integration Points
These runtime drivers are the semantic counterparts to the compile-only widening or reduction sources they include. By including `widen_reduc_order-1.c` directly, the file ensures it exercises exactly the same source loop body that the sibling compile-only test checks for RVV code generation.

## Risks
Direct inclusion of another `.c` file keeps the source-of-truth single, but it also means any change in the included file immediately alters both compile-time and runtime coverage. The deterministic initializers cover representative arithmetic behavior, but they are still hand-chosen and may not expose all overflow, NaN, or denormal edge cases.

## Test/Build Signals
`/* { dg-do run { target { riscv_v } } } */` makes this an executable test. `/* { dg-additional-options "-mrvv-vector-bits=scalable -fno-vect-cost-model" } */` configures vector bits and any floating-point assumptions for the runtime check. The immediate correctness signal is that all 1 local assertion or abort sites remain inactive during execution.

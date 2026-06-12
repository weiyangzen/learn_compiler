# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/ternop/ternop_run_zvfh-10.c

## Purpose
This is the `_Float16` runtime checker for ternary-op variant 10 on targets that provide both RVV and `zvfh`. It validates the scalar semantics of the variant-specific ternary expression over several tail sizes.

## Important APIs/Data Structures
It includes `ternop-10.c`, defines a local `TEST_LOOP` harness, and instantiates that harness only for `_Float16`. The size set exercised by this file is `NUM`, `7`, `16`, `77`, `128`, `299`.

## Control Flow
The harness allocates per-test arrays, initializes them with deterministic formulas, calls `ternop__Float16`, and recomputes the expected result using the same scalar expression as the included compile source for every lane.

## Dependencies
Its direct dependency is `ternop-10.c`. The run target is explicitly constrained to `riscv_v && riscv_zvfh`, and the options request scalable vector bits plus `-ffast-math`.

## Integration Points
This file is the half-precision runtime counterpart to `ternop_run-*` and to the compile-only `ternop-*` source for the same variant number. It narrows coverage to `_Float16` but expands target-feature specificity.

## Risks
Half-precision arithmetic is the most numerically fragile branch in this family. The oracle depends on the C frontend and the RVV backend agreeing on `_Float16` evaluation and conversion details under `-ffast-math`.

## Test/Build Signals
The meaningful signals are `dg-do run { target { riscv_v && riscv_zvfh`, `-mrvv-vector-bits=scalable -ffast-math`.

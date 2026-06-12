# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/struct/struct_vect_noseg_run-5.c

## Purpose
This file reuses an existing struct-vectorization runtime harness while forcing `-mno-autovec-segment`. It exists to prove that disabling segment lowering preserves program semantics.

## Important APIs/Data Structures
It contributes no new functions or arrays. The substantive API decision is the include chain to the already-defined runtime test plus the explicit no-segment compile option.

## Control Flow
No new control flow is introduced. The included runtime harness still initializes arithmetic progressions, runs the `f*`/`g*` or direct accumulation functions, and checks every expected result.

## Dependencies
Its direct dependency is `struct_vect_run-5.c`. The wrapper also depends on the underlying runtime test remaining parameterized enough to tolerate the changed code-generation option.

## Integration Points
This file is the runtime fallback partner for the corresponding segmented and no-segment compile tests. It keeps the semantic oracle identical while exercising a different lowering policy.

## Risks
Because the wrapper is only a configuration layer, local risk is mainly option drift and include-chain drift. Any change in the included runtime test immediately changes this file’s meaning too.

## Test/Build Signals
The meaningful signals are `dg-do run { target { riscv_v`, `-std=c99 -mrvv-vector-bits=zvl -funroll-all-loops -fno-schedule-insns -fno-schedule-insns2 -mno-autovec-segment`.

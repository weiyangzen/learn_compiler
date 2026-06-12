# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/struct/struct_vect_run-1.c

## Purpose
This file is the primary runtime harness for the struct vectorization family. It executes the shared load/store functions over deterministic arithmetic-progressions and validates every resulting array slot.

## Important APIs/Data Structures
It includes the shared definition source `struct_vect-1.c` and provides global arrays `a`, `b`, `c`, `d`, `a2`, `b2`, `c2`, `d2`, and `e`, plus helpers `init_array` and `check_array`. The trip count is `1024` in this harness shape.

## Control Flow
The `main` function walks through every `f2`…`f8` and `g2`…`g8` function in sequence. For each call it initializes source arrays with an arithmetic progression, invokes the tested function, and then checks that the output sequence has the exact expected base and stride.

## Dependencies
Its local dependency is the included compile source that defines the `f*` and `g*` functions. It also depends on `riscv_v` as a run target and on the exact `TYPE`/`ITYPE` definitions inherited from wrappers.

## Integration Points
Typed runtime wrappers include this file after overriding `TYPE`, `ITYPE`, or `N`. The no-segment runtime wrappers then include those typed wrappers to reuse the same semantic oracle under different lowering options.

## Risks
The global-array approach keeps the oracle simple but makes the file sensitive to any mismatch between the expected arithmetic progression and the chosen `TYPE` width. Large fixed arrays also assume a normal testsuite execution environment with enough stack or data space.

## Test/Build Signals
The runtime signal is a clean exit after all checks; the build signal is `dg-do run { target { riscv_v`, `-std=c99 -mrvv-vector-bits=zvl -funroll-all-loops -fno-schedule-insns -fno-schedule-insns2`.

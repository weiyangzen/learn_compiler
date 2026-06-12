# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/mov-9.c

## Purpose
Regression for “tieable” RVV types that share the same LMUL but differ in element width. It checks whether GCC can reuse compatible vector registers across multiple typed loads and sequential stores without introducing unnecessary copies.

## Important APIs and Data Structures
The file uses `vint8mf2_t`, `vint16mf2_t`, `vint32mf2_t`, `vint8mf4_t`, and `vint16mf4_t` from `riscv_vector.h`. `check-function-bodies` comments are used to enforce the expected store ordering and the absence of extra move noise in the generated body.

## Control Flow
`mov1` loads three compatible RVV objects from one input base and stores them at byte-shifted output offsets; `mov2` does the same for two smaller types. The important control-flow property is that all values stay live together long enough to test register tying across types with a shared LMUL.

## Dependencies
Dependencies are the RVV target flags `-march=rv32gcv -mabi=ilp32d -O3 -fno-schedule-insns -fno-schedule-insns2`, the vector typedefs in `riscv_vector.h`, and DejaGNU function-body matching.

## Integration Points
This source integrates with GCC's register-allocation and mode-tying logic for RVV rather than just raw move instruction selection.

## Risks
If backend changes stop treating same-LMUL RVV modes as tieable, extra register copies or different store sequences may appear and break the regex. The disabled schedulers indicate the test is intentionally brittle to preserve a stable body shape.

## Test/Build Signals
The build signal is compile-only. `check-function-bodies` must see the expected loads, stores, pointer bumps, and returns for both functions without extra scheduling noise.

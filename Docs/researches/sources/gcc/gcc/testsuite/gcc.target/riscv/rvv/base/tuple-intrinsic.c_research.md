# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/tuple-intrinsic.c

## Purpose
Covers tuple-aware segmented indexed load/store intrinsics, ensuring tuple types can cross the intrinsic API boundary for both indexed stores and indexed loads.

## Important APIs/Data Structures
- Intrinsics/macros: __riscv_vsoxseg3ei64_v_f16mf4x3, __riscv_vsoxseg3ei32_v_i32mf2x3, __riscv_vsoxseg4ei16_v_i32mf2x4, __riscv_vloxseg2ei8_v_f64m4x2

## Control Flow
Each function is a one-call wrapper around a segmented indexed tuple intrinsic. There are no loops or branches; the test is about front-end typing and direct backend intrinsic expansion.

## Dependencies
- Headers: riscv_vector.h
- DejaGnu mode: compile }
- Primary compile options: -march=rv64gcv_zvfh -mabi=lp64d -O3 -fno-schedule-insns -fno-schedule-insns2

## Integration Points
- Exercises the `riscv_vector.h` intrinsic API surface, so it touches both front-end builtin registration and backend expanders/patterns.
- Touches GCC handling of RVV tuple typedefs, tuple register groups, and tuple memory layout decisions.

## Risks
- Tuple layout or LMUL grouping regressions could silently change whether the backend uses scalarized loads/stores or whole-register transfers.

## Test/Build Signals
Compile mode: compile }. Target/options: -march=rv64gcv_zvfh -mabi=lp64d -O3 -fno-schedule-insns -fno-schedule-insns2.

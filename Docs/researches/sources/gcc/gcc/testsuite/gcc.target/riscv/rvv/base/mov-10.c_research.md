# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/mov-10.c

## Purpose
RVV register-to-register move regression for signed integer vector types. It forces GCC to materialize explicit `vmv1r.v`, `vmv2r.v`, `vmv4r.v`, and `vmv8r.v` instructions rather than silently coalescing away the copy.

## Important APIs and Data Structures
The file uses pinned register variables such as `register vint8mf8_t v1 asm("v1")` and `register vint32m4_t v8 asm("v8")`, plus `asm volatile ("# %0"::"vr"(...))` anchors to keep both source and destination vector registers observable. The vector data types come from `riscv_vector.h`, and `check-function-bodies` provides the verification layer.

## Control Flow
Each wrapper loads a vector into a fixed source register, emits an anchor asm, assigns it to a second fixed register, stores the second register, and emits another anchor. The comments require the matching `vmv?r.v` width based on the LMUL of the pinned registers, spanning signed 8-bit, 16-bit, 32-bit, and 64-bit families.

## Dependencies
Dependencies include `-march=rv32gcv -mabi=ilp32d -O3 -fno-schedule-insns -fno-schedule-insns2`, RVV typedefs from `riscv_vector.h`, inline-asm register constraints, and the DejaGNU body checker.

## Integration Points
It integrates with the backend's copy-lowering and register-allocation logic under explicit physical-register pressure. The file specifically probes the path that turns a C assignment between pinned RVV variables into a concrete `vmv?r.v` instruction.

## Risks
This test is intentionally fragile: scheduler motion, register coalescing changes, or different anchoring behavior will alter the exact body and can fail the regex. That brittleness is the point, because the file exists to lock down explicit move emission.

## Test/Build Signals
Compile-time success requires `check-function-bodies` to find the pinned-load, `vmv?r.v`, and return pattern for all 22 functions. There is no runtime execution.

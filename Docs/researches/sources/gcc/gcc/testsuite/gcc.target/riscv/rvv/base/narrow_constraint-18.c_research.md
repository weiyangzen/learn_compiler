# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/narrow_constraint-18.c

## Purpose
Signed and unsigned less-than comparison variant of the previous mask-allocation stress test. It exercises `vmsltu_vv_u16m8_b2` together with `vmslt_vv` on `i32m8` and `i32m1` vectors to validate mask-result placement for less-than comparisons under pressure.

## Important APIs and Data Structures
The file uses `__riscv_vmsltu_vv_u16m8_b2_m`, `__riscv_vmsltu_vv_u16m8_b2_mu`, `__riscv_vmslt_vv_i32m8_b4`, `__riscv_vmslt_vv_i32m8_b4_m`, `__riscv_vmslt_vv_i32m8_b4_mu`, and analogous `m1` and `b32` forms, plus mask loads and stores and large inline-asm clobber lists. Those APIs create boolean result vectors whose placement is the real subject of the test.

## Control Flow
The control flow matches the equality file: early functions use explicit register-pressure envelopes around wide `u16m8` compares, and later functions use ordinary loads plus loops on 32-bit data. That split ensures both hand-shaped and organically optimized pressure scenarios are covered.

## Dependencies
Dependencies are `-march=rv32gcv -mabi=ilp32d -O3 -fno-sched-pressure`, `riscv_vector.h`, and backend support for signed and unsigned vector less-than compares that return masks.

## Integration Points
Integration is with GCC's mask-result allocation for compare instructions, particularly where wide data vectors feed small boolean result groups.

## Risks
Less-than comparisons can have different lowering paths than equality comparisons, so this file guards against opcode-specific allocation regressions. As before, any extra `vmv` or `csrr` suggests the constraint was not modeled tightly enough.

## Test/Build Signals
The build signal is successful compilation plus `scan-assembler-not {vmv}` and `scan-assembler-not {csrr}`.

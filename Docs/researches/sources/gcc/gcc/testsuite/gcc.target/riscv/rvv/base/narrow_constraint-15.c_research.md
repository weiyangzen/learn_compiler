# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/narrow_constraint-15.c

## Purpose
Register-pressure regression for `vmadc_vv`, the carry-producing form without an explicit carry-in mask. It checks whether GCC can place the resulting boolean vector in a legal destination register under heavy clobber pressure for both `m2` and `mf2` source widths.

## Important APIs and Data Structures
Important APIs are `__riscv_vle16_v_i16m2`, `__riscv_vle16_v_i16mf2`, `__riscv_vmadc_vv_i16m2_b8`, `__riscv_vmadc_vv_i16mf2_b32`, and the final `vsm` mask stores. Inline asm blocks that clobber most vector registers act as a second-layer data structure by defining which physical registers are even available.

## Control Flow
Each helper reserves nearly the full vector register file, computes a carry mask from two live operand vectors, and stores the boolean result. The family of functions varies the remaining free registers to force different allocation edge cases while keeping the core operation constant.

## Dependencies
Dependencies are `-march=rv32gcv -mabi=ilp32d -O3`, `riscv_vector.h`, and backend support for mask-producing `vmadc_vv` intrinsics.

## Integration Points
It integrates with GCC's RVV compare and mask allocation path and specifically targets the register model for carry-result booleans when no incoming mask operand is present.

## Risks
If the allocator does not understand the narrow mask constraint precisely, it will tend to repair the situation with vector moves or CSR traffic. The file rejects both outcomes with final assembler scans.

## Test/Build Signals
The build signal is compile-only with `scan-assembler-not {vmv}` and `scan-assembler-not {csrr}`.

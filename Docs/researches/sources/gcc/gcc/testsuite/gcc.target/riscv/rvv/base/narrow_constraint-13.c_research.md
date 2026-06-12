# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/narrow_constraint-13.c

## Purpose
Mask-producing arithmetic-carry regression for `vmadc_vvm`. It uses large inline-asm clobber sets to reserve most vector registers and then checks whether GCC can still compute the carry-out mask from 16-bit vector operands without inserting extra moves or CSR reads.

## Important APIs and Data Structures
The key APIs are `__riscv_vle16_v_i16m2`, `__riscv_vle16_v_i16mf2`, `__riscv_vlm_v_b8`, `__riscv_vlm_v_b32`, `__riscv_vmadc_vvm_i16m2_b8`, `__riscv_vmadc_vvm_i16mf2_b32`, and `__riscv_vsm_v_b8` and `__riscv_vsm_v_b32`. The mask result types (`vbool8_t` and `vbool32_t`) are the constrained outputs that must fit around the clobbered register landscape.

## Control Flow
Each function loads two data vectors and an input mask, executes an inline asm block that marks most vector registers unavailable, performs `vmadc_vvm`, and stores the resulting mask. Different clobber lists create slightly different remaining register windows so the allocator must solve the same operation under multiple tight placements.

## Dependencies
Dependencies are `-march=rv32gcv -mabi=ilp32d -O3`, `riscv_vector.h`, and backend support for mask-producing vector add-with-carry operations.

## Integration Points
The file integrates with GCC's RVV compare and mask register class handling and the allocator's ability to route mask results in a nearly exhausted vector register file.

## Risks
Because the inline asm removes most fallback space, any weakness in register constraint modeling will typically appear as inserted `vmv` instructions or CSR workarounds. The testcase explicitly forbids both artifacts.

## Test/Build Signals
Success is compile-only plus `scan-assembler-not {vmv}` and `scan-assembler-not {csrr}`.

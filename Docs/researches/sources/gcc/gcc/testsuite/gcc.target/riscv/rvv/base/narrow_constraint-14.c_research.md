# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/narrow_constraint-14.c

## Purpose
Borrow-mask companion to `narrow_constraint-13.c`, covering `vmsbc_vvm`. It verifies that masked subtract-with-borrow operations can produce their carry and borrow mask results under severe vector-register pressure without requiring repair moves.

## Important APIs and Data Structures
The important APIs are `__riscv_vle16_v_i16m2`, `__riscv_vle16_v_i16mf2`, mask loads for `vbool8_t` and `vbool32_t`, and the RVV intrinsics `__riscv_vmsbc_vvm_i16m2_b8` and `__riscv_vmsbc_vvm_i16mf2_b32`. Large inline-asm clobber lists are part of the effective test harness because they define the constrained register environment.

## Control Flow
The control flow is the same pressure pattern repeated across two LMUL scales: load operands and an input mask, reserve almost the whole vector file through inline asm, compute the borrow mask, then store it. Several variants alter which registers remain free so allocator choices are exercised from multiple angles.

## Dependencies
Dependencies are `-march=rv32gcv -mabi=ilp32d -O3`, `riscv_vector.h`, and correct backend support for `vmsbc_vvm` mask-result allocation.

## Integration Points
This file integrates with GCC's RVV mask-result handling for subtract-with-borrow operations, complementing the add-with-carry coverage in the previous file.

## Risks
The principal risk is that the allocator may fail to honor the constrained mask destination and compensate with `vmv` or CSR traffic. The final scan forbids both because the intended hardware pattern should fit directly.

## Test/Build Signals
The build signal is compile success plus `scan-assembler-not {vmv}` and `scan-assembler-not {csrr}`.

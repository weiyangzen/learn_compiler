# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/narrow_constraint-16.c

## Purpose
Borrow-result analogue of `narrow_constraint-15.c`, covering `vmsbc_vv` without an incoming mask. The objective is to prove that mask-producing subtract-with-borrow operations still satisfy narrow destination constraints under aggressive vector-register clobbering.

## Important APIs and Data Structures
The file uses `__riscv_vle16_v_i16m2`, `__riscv_vle16_v_i16mf2`, `__riscv_vmsbc_vv_i16m2_b8`, `__riscv_vmsbc_vv_i16mf2_b32`, and `vsm` mask stores, with large inline-asm clobber lists removing most vector registers from consideration. The result mask types `vbool8_t` and `vbool32_t` are the critical constrained outputs.

## Control Flow
Control flow mirrors the previous file: load operands, declare most vector registers clobbered, compute the borrow mask, and store it. Multiple functions differ only in which register holes remain, making the testcase a pure allocator stress harness.

## Dependencies
Dependencies are `-march=rv32gcv -mabi=ilp32d -O3`, the RVV intrinsic declarations in `riscv_vector.h`, and backend support for `vmsbc_vv` mask-result placement.

## Integration Points
This source integrates with the GCC RVV mask-result allocation logic for subtract-with-borrow operations and complements both the masked and unmasked `vmadc` tests.

## Risks
The same failure mode applies: a mis-modeled constraint usually appears as inserted `vmv` instructions or CSR-based workarounds. Those are explicitly forbidden by the final scan.

## Test/Build Signals
The build signal is compile success plus `scan-assembler-not {vmv}` and `scan-assembler-not {csrr}`.

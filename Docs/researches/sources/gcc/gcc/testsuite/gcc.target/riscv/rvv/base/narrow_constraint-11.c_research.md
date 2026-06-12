# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/narrow_constraint-11.c

## Purpose
Variant of the floating narrowing-constraint test that mixes ordinary `vfncvt_f_f_w` cases with round-to-odd `vfncvt_rod_f_f_w` cases. The objective is to verify that both conversion families obey the same narrow destination register constraints under pressure.

## Important APIs and Data Structures
The important APIs are `__riscv_vfncvt_f_f_w_f32mf2`, `__riscv_vfncvt_f_f_w_f32mf2_tu`, `__riscv_vfncvt_rod_f_f_w_f32m1`, `__riscv_vfncvt_rod_f_f_w_f32m1_tu`, associated `vle64` and `vle32` and `vse32` intrinsics, and mask loads for `vbool64_t` and `vbool32_t`. These operate on wide `vfloat64*` sources and narrower `vfloat32*` destinations.

## Control Flow
As in the previous file, the helpers progress from simple conversions to masked, tail-preserving, repeated, and loop-driven cases. The added round-to-odd family ensures the allocator logic is not accidentally special-cased only for the default narrowing conversion opcode.

## Dependencies
Dependencies are `-march=rv32gcv -mabi=ilp32d -O3`, RVV floating intrinsic support in `riscv_vector.h`, and correct backend modeling of both conversion opcodes.

## Integration Points
This source integrates with the GCC RISC-V intrinsic expander and the register allocator for multiple RVV narrowing FP opcodes that share the same placement restriction.

## Risks
A backend that handles one narrowing opcode well but not the other will still fail here. The same explicit acceptance criteria apply: no compensating `vmv` instructions and no CSR traffic should be needed to satisfy allocation.

## Test/Build Signals
The build signal is compile-only with `scan-assembler-not {vmv}` and `scan-assembler-not {csrr}` as the final checks.

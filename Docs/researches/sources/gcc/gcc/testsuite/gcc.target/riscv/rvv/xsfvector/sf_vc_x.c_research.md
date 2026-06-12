# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/xsfvector/sf_vc_x.c

## Purpose
This file tests SiFive `sf.vc` intrinsics that take scalar integer register operands. It covers pure scalar/vector forms, destination-preserving forms, and widening forms to verify the correct `sf.vc` x-register encoding is chosen.

## Important APIs/Data Structures
Important APIs include `__riscv_sf_vc_v_x_*`, `__riscv_sf_vc_x_*`, `__riscv_sf_vc_v_xv_*`, `__riscv_sf_vc_xv_*`, `__riscv_sf_vc_v_xvv_*`, `__riscv_sf_vc_xvv_*`, `__riscv_sf_vc_v_xvw_*`, and `__riscv_sf_vc_xvw_*`. Representative intrinsic names in this file are __riscv_sf_vc_v_x_se_u32m1, __riscv_sf_vc_v_x_u32m1, __riscv_sf_vc_v_xv_se_u32m2, __riscv_sf_vc_v_xv_u32m2, __riscv_sf_vc_v_xvv_se_u16m1, __riscv_sf_vc_v_xvv_u16m1, __riscv_sf_vc_v_xvw_se_u32m1, __riscv_sf_vc_v_xvw_u32m1, __riscv_sf_vc_x_se_u16m8, __riscv_sf_vc_xv_se_u16m4, and 2 more. The main data structures are RVV vector typedefs from `sifive_vector.h`; there are no custom structs.

## Control Flow
Each function is a thin wrapper around one intrinsic call. The real test logic lives in the adjacent `check-function-bodies` comments, which specify the expected `vsetivli` shape and exact `sf.vc...` mnemonic for each wrapper.

## Dependencies
The file depends on `sifive_vector.h`, which itself wraps header inclusion to avoid host `stdint` leakage. It also depends on `-march=rv64gcv_xsfvcp` enabling the vendor extension and on the DejaGNU function-body checker to compare emitted assembly against the embedded regex blocks.

## Integration Points
Integration is between the intrinsic declaration layer, GCC RVV lowering, and the final assembler output matcher. `_se_` entry points exercise alternate frontend APIs that should still converge on the same backend opcode family.

## Risks
These tests are sensitive to assembler spelling, operand formatting, and `vsetivli` policy defaults. Because they are compile-only and regex-driven, a semantically wrong implementation could still pass if it accidentally emits the expected textual pattern.

## Test/Build Signals
The file is compiled for `rv64gcv_xsfvcp` at `-O3` and ends with `/* { dg-final { check-function-bodies "**" "" } } */`. Success requires every commented function-body regex to match the emitted assembly for the corresponding wrapper.


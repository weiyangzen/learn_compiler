# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/xsfvector/sf_vc_f.c

## Purpose
This file tests SiFive `sf.vc` conversion-style intrinsics that take floating-point scalar operands. It mixes result-returning and void forms to check both vector-producing and side-effecting API shapes while using embedded body comments as exact assembly expectations.

## Important APIs/Data Structures
The key APIs are `__riscv_sf_vc_v_fv_*`, `__riscv_sf_vc_fv_*`, `__riscv_sf_vc_v_fvv_*`, `__riscv_sf_vc_fvv_*`, and `__riscv_sf_vc_fvw_*` families declared through `sifive_vector.h`, along with local aliases `float16_t`, `float32_t`, and `float64_t`. Representative intrinsic names in this file are __riscv_sf_vc_fv_se_u16mf2, __riscv_sf_vc_fvv_se_u32m8, __riscv_sf_vc_fvw_se_u32m2, __riscv_sf_vc_v_fv_se_u16mf4, __riscv_sf_vc_v_fv_u16mf4, __riscv_sf_vc_v_fvv_se_u16m1, __riscv_sf_vc_v_fvv_u16m1. The main data structures are RVV vector typedefs from `sifive_vector.h`; there are no custom structs.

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


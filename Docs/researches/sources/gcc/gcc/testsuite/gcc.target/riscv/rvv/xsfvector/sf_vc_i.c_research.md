# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/xsfvector/sf_vc_i.c

## Purpose
This file tests SiFive `sf.vc` intrinsics driven by immediate operands. It covers direct-immediate, vector-plus-immediate, vector-destination plus immediate, and widening variants so the backend can be checked across multiple operand encodings.

## Important APIs/Data Structures
Important APIs include `__riscv_sf_vc_v_i_*`, `__riscv_sf_vc_i_*`, `__riscv_sf_vc_v_iv_*`, `__riscv_sf_vc_iv_*`, `__riscv_sf_vc_v_ivv_*`, `__riscv_sf_vc_ivv_*`, `__riscv_sf_vc_v_ivw_*`, and `__riscv_sf_vc_ivw_*`. Representative intrinsic names in this file are __riscv_sf_vc_i_se_u16mf4, __riscv_sf_vc_iv_se_u16m2, __riscv_sf_vc_ivv_se_u64m1, __riscv_sf_vc_ivw_se_u32m4, __riscv_sf_vc_v_i_se_u16m4, __riscv_sf_vc_v_i_u16m4, __riscv_sf_vc_v_iv_se_u32m2, __riscv_sf_vc_v_iv_u32m2, __riscv_sf_vc_v_ivv_se_u8m8, __riscv_sf_vc_v_ivv_u8m8, and 2 more. The main data structures are RVV vector typedefs from `sifive_vector.h`; there are no custom structs.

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


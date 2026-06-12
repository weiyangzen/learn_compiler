# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/narrow_constraint-2.c

## Purpose
Unsigned narrowing-shift regression for the smallest LMUL pairing in this subset. It stresses `vnsrl` and related narrow-result flows from `u16mf4` into `u8mf8`, combining scalar-shift, vector-shift, masked, tail-undisturbed, repeated, and looped forms under optimization.

## Important APIs and Data Structures
Key APIs are `__riscv_vle16_v_u16mf4`, `__riscv_vnsrl_wx_u8mf8`, `__riscv_vnsrl_wv_u8mf8`, `__riscv_vnsrl_wv_u8mf8_tu`, `__riscv_vnsrl_wv_u8mf8_tumu`, `__riscv_vncvt_x_x_w_u8mf8`, and mask operations through `vbool64_t`. The important data structure pattern is a wide unsigned source vector that narrows into a destination register with tighter placement rules.

## Control Flow
The functions alternate between simple one-shot shifts, masked combinations, preserved tails, extra live stores, and loops that repeat the narrow operation several times. That structure keeps the narrow destination live across competing values and exposes allocator mistakes that would otherwise be hidden in a trivial case.

## Dependencies
Dependencies are `-march=rv32gcv -mabi=ilp32d -O3 -fno-schedule-insns -fno-schedule-insns2`, the RVV intrinsic definitions in `riscv_vector.h`, and backend support for narrow shift and result constraints.

## Integration Points
This file integrates with GCC's intrinsic lowering for unsigned narrow shifts and with the allocator path that must model overlap between the wide source and the narrow result register group.

## Risks
If the allocator cannot honor the constraint directly, GCC may insert extra `vmv` or materialize CSR traffic to work around it, which this test treats as a regression. The disabled schedulers help preserve a predictable pressure pattern.

## Test/Build Signals
The final acceptance signal is compile success plus `scan-assembler-not {vmv}` and `scan-assembler-not {csrr}`.

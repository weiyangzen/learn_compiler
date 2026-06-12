# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/narrow_constraint-3.c

## Purpose
Larger-LMUL companion to `narrow_constraint-2.c`, this file stresses unsigned narrowing right shifts from `u16m2` into `u8m1`. The broader register groups make the overlap constraint harder, so the testcase expands the same masked, tail-undisturbed, multi-store, and looped patterns at a more demanding LMUL.

## Important APIs and Data Structures
The file uses `riscv_vector.h` intrinsics such as `__riscv_vle16_v_u16m2`, `__riscv_vnsrl_wx_u8m1`, `__riscv_vnsrl_wv_u8m1`, `__riscv_vnsrl_wv_u8m1_tu`, `__riscv_vnsrl_wv_u8m1_tumu`, and `__riscv_vncvt_x_x_w_u8m1`, together with masks of type `vbool8_t`. The main live data structures are the wide source vectors, narrow results, optional preserved tails, and masks.

## Control Flow
Control flow ranges from straight-line shift wrappers to repeated-update loops and scenarios where the original wide source plus the prior narrow result must both survive until multiple stores complete. That shape is designed to expose incorrect register reuse or extra move insertion.

## Dependencies
Dependencies are the RVV target flags `-march=rv32gcv -mabi=ilp32d -O3 -fno-schedule-insns -fno-schedule-insns2`, `riscv_vector.h`, and the backend implementation of narrow-result constraints.

## Integration Points
Integration happens at the boundary between RVV intrinsic expansion, reload, and the register allocator for LMUL-heavy narrow operations.

## Risks
Because the file combines wide LMUL groups, masks, and repeated tail-preserving operations, it is especially vulnerable to regressions that force temporary vector moves or CSR-based coordination. The test explicitly forbids those artifacts.

## Test/Build Signals
The build signal is compile-only plus `scan-assembler-not {vmv}` and `scan-assembler-not {csrr}`.

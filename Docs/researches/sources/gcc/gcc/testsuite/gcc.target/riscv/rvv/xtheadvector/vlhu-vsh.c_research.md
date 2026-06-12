# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/xtheadvector/vlhu-vsh.c

## Purpose
This file tests T-Head special load/store intrinsics for unsigned halfword load sequences and their interaction with ordinary RVV arithmetic. It uses three wrappers to cover plain tail-undisturbed, masked, and mask-undisturbed forms, then checks the full function bodies against expected `th.` mnemonics.

## Important APIs/Data Structures
Important APIs include T-Head memory intrinsics such as __riscv_th_vlhu_v_u32m1, __riscv_th_vlhu_v_u32m1_m, __riscv_th_vlhu_v_u32m1_tu, __riscv_th_vlhu_v_u32m1_tumu, __riscv_th_vsh_v_u32m1 together with standard RVV arithmetic helpers such as __riscv_vadd_vx_u32m1, __riscv_vadd_vx_u32m1_m, __riscv_vadd_vx_u32m1_tu, __riscv_vadd_vx_u32m1_tumu. The main data structures are `vint32m1_t` or `vuint32m1_t` vectors and their matching `vbool32_t` masks.

## Control Flow
The file has three straight-line wrappers. `f1` uses unmasked load, arithmetic, and store; `f2` introduces a separately loaded mask and masked forms; `f3` adds tail/mask-undisturbed forms that preserve an input destination vector while still combining T-Head memory ops with standard RVV arithmetic.

## Dependencies
The source depends on `riscv_th_vector.h` for T-Head intrinsic declarations, on xtheadvector target options, and on the DejaGNU function-body matcher. It also relies on an `asm volatile ("":::"memory")` barrier in masked variants so the compiler keeps mask materialization and memory operations in the intended order.

## Integration Points
This file integrates T-Head-specific memory instructions `th.vlhu.v`/`th.vsh.v` with generic RVV arithmetic and mask policy handling. It verifies that mixed use of vendor and standard intrinsics still produces coherent T-Head assembly in one function body.

## Risks
These tests are precise but brittle because they match whole function bodies. Legitimate scheduling or register-allocation changes can require regex updates even when semantics are unchanged; conversely, runtime data correctness is not exercised because the tests are compile-only.

## Test/Build Signals
The file is compiled with `check-function-bodies` enabled. Each of `f1`, `f2`, and `f3` has an attached regex block that must match the emitted assembly, including the expected `th.vsetvli` mode changes and masked `v0.t` variants where applicable.


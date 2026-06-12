# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/narrow_constraint-10.c

## Purpose
Floating-point narrowing-conversion regression using the standard `vfncvt_f_f_w` path from 64-bit float vectors to 32-bit float vectors. The file exercises mf2 and m1 destination sizes, masks, preserved tails, repeated conversions, and loops to check that the narrow result register constraints are handled without extra copies.

## Important APIs and Data Structures
Important APIs include `__riscv_vle64_v_f64m1`, `__riscv_vle64_v_f64m2`, `__riscv_vfncvt_f_f_w_f32mf2`, `__riscv_vfncvt_f_f_w_f32m1_tu`, `__riscv_vfadd_vv_f64m1`, `__riscv_vfadd_vv_f64m2`, and mask loads through `vbool64_t` and `vbool32_t`. The central data-structure pattern is a wide floating-point source vector narrowed into a smaller LMUL destination under live-range pressure.

## Control Flow
The file starts with simple one-shot conversions and expands into masked, tail-undisturbed, looped, and repeated-update cases that keep both the wide source and the narrow result live while unrelated vector values are also present. That combination is specifically aimed at allocator and reload behavior rather than arithmetic correctness.

## Dependencies
Dependencies are RVV compilation with `-march=rv32gcv -mabi=ilp32d -O3`, `riscv_vector.h`, and backend support for RVV floating narrowing conversions.

## Integration Points
It integrates with GCC's lowering of RVV floating intrinsics and with the allocator path that models overlapping source and destination groups for narrowing FP conversions.

## Risks
Regressions typically show up as inserted `vmv` instructions or CSR traffic used to route around the constraint. The test treats either artifact as failure because the purpose is to keep the conversion in-place when the hardware pattern allows it.

## Test/Build Signals
The build signal is compile-only plus `scan-assembler-not {vmv}` and `scan-assembler-not {csrr}`.

# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/narrow_constraint-29.c

## Purpose
Floating comparison-mask allocation regression for vector-vector equality. It exercises `vmfeq_vv` on `f32m8` and `f32m1` data, covering masked, mask-undisturbed, self-compare, and looped cases to verify that boolean result masks are placed directly under pressure.

## Important APIs and Data Structures
The file uses `__riscv_vle32_v_f32m8`, `__riscv_vle32_v_f32m1`, `__riscv_vmfeq_vv_f32m8_b4`, `__riscv_vmfeq_vv_f32m8_b4_m`, `__riscv_vmfeq_vv_f32m8_b4_mu`, and the `f32m1` and `b32` equivalents. Large inline-asm clobber blocks and final `vsm` stores are important parts of the test harness because they define how little register space the mask allocator has.

## Control Flow
Early helpers force wide `f32m8` comparisons through explicit register-pressure windows. Later helpers use loads, masked loads, and loops so the same mask result logic is tested in ordinary optimized code where multiple float vectors and masks stay live together.

## Dependencies
Dependencies are `-march=rv32gcv -mabi=ilp32d -O3 -fno-sched-pressure`, `riscv_vector.h`, and backend support for floating vector-equality compares returning boolean masks.

## Integration Points
This file integrates with GCC's FP compare lowering path, which is separate from the integer compare family even though the result type is still an RVV boolean mask.

## Risks
Floating compare lowering can regress independently of integer compare lowering. The file therefore uses the same strict acceptance rule: no rescue `vmv` moves and no CSR traffic may appear.

## Test/Build Signals
The build signal is compile-only plus `scan-assembler-not {vmv}` and `scan-assembler-not {csrr}`.

# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/narrow_constraint-30.c

## Purpose
Floating scalar-comparison mask regression using `vmfeq_vf`. It tests equality between float vectors and a scalar `float x`, verifying that mask results for `f32m8` and `f32m1` paths are allocated directly despite explicit register clobbers and long live ranges.

## Important APIs and Data Structures
Important APIs are `__riscv_vmfeq_vf_f32m8_b4_m`, `__riscv_vmfeq_vf_f32m8_b4_mu`, `__riscv_vmfeq_vf_f32m8_b4`, and the corresponding `f32m1` and `b32` forms, together with `vle32`, masked `vle32`, `vlm`, and `vsm`. The scalar parameter `x` and the inline-asm clobber lists are both core to the test because they choose the `vf` opcode family and constrain register allocation.

## Control Flow
The first group of functions performs wide `f32m8` comparisons against a scalar under explicit register pressure; the second group repeats the same family in simpler load and masked-load and loop settings. That structure ensures both hand-crafted and naturally optimized live ranges are checked for the same scalar-FP compare opcode.

## Dependencies
Dependencies are `-march=rv32gcv -mabi=ilp32d -O3 -fno-sched-pressure`, `riscv_vector.h`, and backend support for scalar floating compares that return RVV mask values.

## Integration Points
This file integrates with GCC's `vf` compare lowering and the shared mask allocator for floating boolean results, complementing the vector-vector FP compare coverage in `narrow_constraint-29.c`.

## Risks
Scalar-FP compares can choose different temporary or immediate paths than vector-vector compares, so this file prevents those differences from hiding a mask-allocation regression. The final assembler must contain neither `vmv` nor `csrr`.

## Test/Build Signals
The build signal is compile-only with `scan-assembler-not {vmv}` and `scan-assembler-not {csrr}`.

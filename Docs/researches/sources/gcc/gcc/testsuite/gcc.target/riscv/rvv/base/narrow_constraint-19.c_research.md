# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/narrow_constraint-19.c

## Purpose
Scalar-comparison equality stress test using `vmseq_vx`. It validates mask-result placement when wide vectors compare against a variable scalar operand, covering both `u16m8` and `i32m8` and `i32m1` forms under heavy register pressure and in looped live ranges.

## Important APIs and Data Structures
Important APIs are `__riscv_vmseq_vx_u16m8_b2_m`, `__riscv_vmseq_vx_u16m8_b2_mu`, `__riscv_vmseq_vx_i32m8_b4`, `__riscv_vmseq_vx_i32m8_b4_m`, `__riscv_vmseq_vx_i32m8_b4_mu`, and the corresponding `i32m1` and `b32` forms. The scalar parameter `x` is a meaningful part of the interface because it drives the `vx` opcode family rather than `vv` comparison lowering.

## Control Flow
The early functions combine a loaded wide vector, a loaded mask, a scalar argument, and large inline-asm clobber sets before producing a boolean result. Later functions repeat the same comparison family in simpler live-range and loop contexts so the allocator is tested both with and without explicit clobber envelopes.

## Dependencies
Dependencies are `-march=rv32gcv -mabi=ilp32d -O3 -fno-sched-pressure`, `riscv_vector.h`, and backend support for `vx` compare lowering.

## Integration Points
This file integrates with the RISC-V backend path that materializes scalar-to-vector comparisons and then routes the result into RVV mask registers.

## Risks
The presence of a scalar operand changes code generation enough that a backend might regress here while still passing `vv` comparisons. The no-`vmv` and no-`csrr` scans make that regression visible.

## Test/Build Signals
The build signal is compile-only with `scan-assembler-not {vmv}` and `scan-assembler-not {csrr}`.

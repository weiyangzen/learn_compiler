# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/narrow_constraint-20.c

## Purpose
Scalar less-than comparison stress test using `vmsltu_vx` and `vmslt_vx`. It extends the previous file's `vx` coverage from equality to less-than relations so mask-result constraints are checked for another scalar-compare opcode family.

## Important APIs and Data Structures
Key APIs are `__riscv_vmsltu_vx_u16m8_b2_m`, `__riscv_vmsltu_vx_u16m8_b2_mu`, `__riscv_vmslt_vx_i32m8_b4`, `__riscv_vmslt_vx_i32m8_b4_m`, `__riscv_vmslt_vx_i32m8_b4_mu`, and the `i32m1` equivalents. The output mask types and inline-asm clobber blocks are central data structures because they shape the allocation problem.

## Control Flow
The file uses the same two-phase control flow as the equality case: explicit clobber-driven wide-vector pressure first, then simpler looped compare and update and store sequences on 32-bit vectors. That design checks both worst-case placement and ordinary optimized live ranges for the same opcode family.

## Dependencies
Dependencies are `-march=rv32gcv -mabi=ilp32d -O3 -fno-sched-pressure`, `riscv_vector.h`, and backend support for scalar less-than RVV compares.

## Integration Points
Integration occurs in GCC's `vx` comparison lowering and boolean result allocation for both unsigned and signed less-than operations.

## Risks
Backend changes sometimes special-case equality and less-than compares differently, so this file closes that gap. The final assembler must still show no rescue `vmv` moves and no CSR traffic.

## Test/Build Signals
The build signal is compile success plus `scan-assembler-not {vmv}` and `scan-assembler-not {csrr}`.

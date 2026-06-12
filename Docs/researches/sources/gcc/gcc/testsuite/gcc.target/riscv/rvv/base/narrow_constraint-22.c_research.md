# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/narrow_constraint-22.c

## Purpose
Immediate less-than variant using the fixed constant `-15`. It verifies that `vmsltu_vx` and `vmslt_vx` immediate-style comparisons still place their boolean results directly in legal mask registers under constrained allocation conditions.

## Important APIs and Data Structures
The file uses `__riscv_vmsltu_vx_u16m8_b2_m`, `__riscv_vmsltu_vx_u16m8_b2_mu`, `__riscv_vmslt_vx_i32m8_b4`, `__riscv_vmslt_vx_i32m8_b4_m`, `__riscv_vmslt_vx_i32m8_b4_mu`, and matching `i32m1` forms. As in the related files, large inline-asm clobber lists and boolean `vsm` stores are part of the effective constraint setup.

## Control Flow
The helpers first build explicit register-pressure envelopes around wide-vector compares and later repeat the compare and update and store pattern inside loops on 32-bit data. Replacing the scalar parameter with the fixed immediate `-15` changes only the compare lowering path while preserving the register-allocation challenge.

## Dependencies
Dependencies are `-march=rv32gcv -mabi=ilp32d -O3 -fno-sched-pressure`, `riscv_vector.h`, and correct backend handling of immediate less-than comparisons.

## Integration Points
This testcase integrates with GCC's immediate RVV compare lowering for signed and unsigned less-than instructions and with the shared mask-result allocator.

## Risks
Because immediate compares may materialize constants or choose different patterns than variable-scalar compares, the file checks that those choices do not spill into vector moves or CSR traffic. Both are forbidden in the final scan.

## Test/Build Signals
The build signal is compile success plus `scan-assembler-not {vmv}` and `scan-assembler-not {csrr}`.

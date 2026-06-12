# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/narrow_constraint-26.c

## Purpose
RV64 immediate less-than stress test using the constant `-15`. It checks that `vmsltu_vx` and `vmslt_vx` on 64-bit vectors preserve direct mask-result placement under the same clobber-heavy allocation scenarios as the variable-scalar file.

## Important APIs and Data Structures
Important APIs are `__riscv_vmsltu_vx_u64m8_b8_m`, `__riscv_vmsltu_vx_u64m8_b8_mu`, `__riscv_vmslt_vx_i64m8_b8`, `__riscv_vmslt_vx_i64m8_b8_m`, `__riscv_vmslt_vx_i64m8_b8_mu`, and the matching `i64m1` forms, all invoked with the fixed immediate `-15`. The critical data structures are still wide RV64 vector operands and narrow boolean mask outputs.

## Control Flow
The control-flow structure is unchanged from the other compare-pressure files: early functions use inline-asm clobbers to simulate a nearly full vector register file, and later functions use loops to keep compare results and inputs live over longer regions. The immediate operand is what distinguishes this file from the variable-scalar counterpart.

## Dependencies
Dependencies are `-march=rv64gcv -mabi=lp64d -O3 -fno-sched-pressure`, `riscv_vector.h`, and backend support for immediate less-than RVV compares on RV64.

## Integration Points
This file integrates with GCC's RV64 immediate compare lowering and with the shared mask-allocation logic for less-than operations.

## Risks
Immediate encoding or constant materialization changes can accidentally introduce extra vector moves or CSR traffic even when variable-scalar compares still pass. The final scan forbids both outcomes.

## Test/Build Signals
The build signal is compile success plus `scan-assembler-not {vmv}` and `scan-assembler-not {csrr}`.

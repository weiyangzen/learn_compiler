# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/narrow_constraint-24.c

## Purpose
RV64 less-than comparison companion to `narrow_constraint-23.c`. It stresses `vmsltu_vx` and `vmslt_vx` on 64-bit vectors so boolean mask result allocation is tested for signed and unsigned less-than operations at RV64 widths.

## Important APIs and Data Structures
The important APIs are `__riscv_vmsltu_vx_u64m8_b8_m`, `__riscv_vmsltu_vx_u64m8_b8_mu`, `__riscv_vmslt_vx_i64m8_b8`, `__riscv_vmslt_vx_i64m8_b8_m`, `__riscv_vmslt_vx_i64m8_b8_mu`, and the matching `i64m1` and `b64` forms. As with the equality file, inline-asm clobber lists and mask stores are essential parts of the pressure model.

## Control Flow
Early functions compute mask results with most vector registers clobbered, while later functions do the same work inside looped update patterns on `i64m8` and `i64m1`. That combination checks both hand-shaped and naturally optimized pressure scenarios for RV64 less-than compares.

## Dependencies
Dependencies are `-march=rv64gcv -mabi=lp64d -O3 -fno-sched-pressure`, `riscv_vector.h`, and backend support for RV64 scalar-less-than compares that return masks.

## Integration Points
This source integrates with GCC's RV64 compare lowering and mask allocation logic, complementing the equality coverage in the preceding file.

## Risks
Any RV64-specific allocation weakness is expected to show up as inserted `vmv` or `csrr` instructions. The final scan forbids both so the compare result must be placed directly.

## Test/Build Signals
The build signal is compile success plus `scan-assembler-not {vmv}` and `scan-assembler-not {csrr}`.

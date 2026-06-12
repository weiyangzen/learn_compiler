# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/narrow_constraint-28.c

## Purpose
RV32 wide-data immediate less-than regression using the constant `0xAAAA`. It checks that `vmsltu_vx` and `vmslt_vx` on 64-bit vectors still place their boolean results directly even when the target ABI is 32-bit and most vector registers are clobbered away.

## Important APIs and Data Structures
Key APIs are `__riscv_vmsltu_vx_u64m8_b8_m`, `__riscv_vmsltu_vx_u64m8_b8_mu`, `__riscv_vmslt_vx_i64m8_b8`, `__riscv_vmslt_vx_i64m8_b8_m`, `__riscv_vmslt_vx_i64m8_b8_mu`, and the `i64m1` and `b64` forms. The data-structure challenge is the same as the previous file: 64-bit vector elements and narrow boolean masks in an RV32 compilation mode.

## Control Flow
The control flow again combines hard inline-asm pressure with later loop-based compare and update and store code. Using the fixed immediate `0xAAAA` makes the file a specific regression for constant-handled less-than compares rather than variable-scalar or equality paths.

## Dependencies
Dependencies are `-march=rv32gcv -mabi=ilp32d -O3 -fno-sched-pressure`, `riscv_vector.h`, and backend support for wide-element compares on RV32.

## Integration Points
It integrates with GCC's handling of RV32 plus 64-bit RVV compare lowering, especially where the compare result is a small mask object constrained to a narrow register group.

## Risks
Any mismatch between wide data handling and immediate compare allocation tends to surface as inserted vector moves or CSR traffic. The file treats both as regressions through final negative scans.

## Test/Build Signals
The build signal is compile success plus `scan-assembler-not {vmv}` and `scan-assembler-not {csrr}`.

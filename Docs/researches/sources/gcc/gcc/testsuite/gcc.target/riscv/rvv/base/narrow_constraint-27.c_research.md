# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/narrow_constraint-27.c

## Purpose
RV32 wide-data immediate-equality regression using the constant `0xAAAA`. It verifies that `vmseq_vx` on `u64m8`, `i64m8`, and `i64m1` still honors mask-result constraints even when 64-bit data is being manipulated on an `rv32gcv` target.

## Important APIs and Data Structures
The important APIs mirror the RV64 equality files: `__riscv_vmseq_vx_u64m8_b8_m`, `__riscv_vmseq_vx_u64m8_b8_mu`, `__riscv_vmseq_vx_i64m8_b8`, `__riscv_vmseq_vx_i64m8_b8_m`, `__riscv_vmseq_vx_i64m8_b8_mu`, and `__riscv_vmseq_vx_i64m1_b64`. The interesting data-structure twist is that the element width is still 64 bits, but the target ABI is `ilp32d`, so wide scalar and immediate handling and register pressure interact differently.

## Control Flow
The file keeps the standard two-phase shape: explicit inline-asm clobber pressure for the first group of functions and simpler looped compare and update and store patterns later. The embedded constant `0xAAAA` forces an immediate and materialization path that is distinct from both the variable-scalar and signed-negative-immediate files.

## Dependencies
Dependencies are `-march=rv32gcv -mabi=ilp32d -O3 -fno-sched-pressure`, `riscv_vector.h`, and backend support for 64-bit RVV compares on RV32 targets.

## Integration Points
It integrates with GCC's cross-width compare lowering and mask allocation logic where 64-bit vector data must coexist with an RV32 scalar and ABI environment.

## Risks
This combination of RV32 ABI, 64-bit vector elements, and immediate comparison is a prime place for allocator and constant-handling regressions. The test rejects any resulting `vmv` or `csrr` workaround sequences.

## Test/Build Signals
The build signal is compile-only plus `scan-assembler-not {vmv}` and `scan-assembler-not {csrr}`.

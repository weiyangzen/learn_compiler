# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/narrow_constraint-23.c

## Purpose
RV64 equality-mask allocation regression for 64-bit data. It checks `vmseq_vx` when `u64m8`, `i64m8`, and `i64m1` vectors compare against a scalar value, with the result landing in `b8` or `b64` masks under register pressure.

## Important APIs and Data Structures
Important APIs are `__riscv_vle64_v_u64m8`, `__riscv_vle64_v_i64m8`, `__riscv_vle64_v_i64m1`, `__riscv_vmseq_vx_u64m8_b8_m`, `__riscv_vmseq_vx_i64m8_b8`, `__riscv_vmseq_vx_i64m1_b64`, and their masked and mask-undisturbed variants. The RV64-only data structures are the 64-bit element vectors and the corresponding wider boolean mask groups.

## Control Flow
The file follows the same pressure pattern as the 32-bit compare tests: explicit inline-asm clobbers around wide-vector comparisons first, then more natural loop-based compare and update and store sequences. Moving to 64-bit data makes the register grouping and mask widths different enough to warrant a separate regression file.

## Dependencies
Dependencies are `-march=rv64gcv -mabi=lp64d -O3 -fno-sched-pressure`, `riscv_vector.h`, and backend support for RV64 RVV compare-to-mask lowering.

## Integration Points
It integrates with GCC's 64-bit RVV compare and mask allocation path, complementing the `rv32gcv` equality files with RV64 register grouping behavior.

## Risks
The principal risk is that RV64-specific grouping or immediate handling forces extra moves or CSR coordination where RV32 cases did not. The file makes those regressions visible by forbidding both `vmv` and `csrr`.

## Test/Build Signals
The build signal is compile-only with `scan-assembler-not {vmv}` and `scan-assembler-not {csrr}`.

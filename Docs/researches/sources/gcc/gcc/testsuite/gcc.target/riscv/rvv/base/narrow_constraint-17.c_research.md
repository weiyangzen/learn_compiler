# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/narrow_constraint-17.c

## Purpose
Comparison-mask pressure test for equality operations. It combines large-LMUL `vmseq_vv_u16m8_b2` mask production with additional `vmseq_vv` coverage on `i32m8` and `i32m1` vectors, including masked and mask-undisturbed forms plus loops.

## Important APIs and Data Structures
Important APIs are `__riscv_vmseq_vv_u16m8_b2_m`, `__riscv_vmseq_vv_u16m8_b2_mu`, `__riscv_vmseq_vv_i32m8_b4`, `__riscv_vmseq_vv_i32m8_b4_m`, `__riscv_vmseq_vv_i32m8_b4_mu`, and the matching `m1` forms for `b32` masks. Inline asm clobber blocks and mask stores via `vsm` are also part of the effective interface because they define the available register set.

## Control Flow
The first group of functions clamps register availability with inline asm before producing a mask from wide `u16m8` inputs. The second group uses ordinary loads and loops on `i32m8` and `i32m1` data so the same equality-mask destination constraints are tested both in hand-crafted pressure and in longer optimized live ranges.

## Dependencies
Dependencies are `-march=rv32gcv -mabi=ilp32d -O3 -fno-sched-pressure`, `riscv_vector.h`, and backend support for RVV compare-to-mask instructions.

## Integration Points
This file integrates with GCC's modeling of boolean mask result registers for equality comparisons across multiple element widths and LMUL sizes.

## Risks
Any allocator regression that routes the mask through an extra vector move or a CSR workaround is considered failure, because the whole point is direct placement of the compare result. The file therefore forbids both `vmv` and `csrr` in the final assembler.

## Test/Build Signals
The build signal is compile-only plus `scan-assembler-not {vmv}` and `scan-assembler-not {csrr}`.

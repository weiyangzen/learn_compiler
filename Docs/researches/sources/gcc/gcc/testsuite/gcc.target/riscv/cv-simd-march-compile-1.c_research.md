# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/cv-simd-march-compile-1.c

## Purpose
Checks lowering or availability of CORE-V extension builtins, ranging from ALU and MAC operations to SIMD operations and branch-immediate forms.

## Important APIs/Data Structures
- Test entry points: `foo1`, `foo2`, `foo3`, `foo4`, `foo5`, `foo6`, `foo7`, `foo8`, and 212 more. These are the observable units the DejaGnu harness compiles or executes.
- Key builtins/intrinsics: `__builtin_riscv_cv_simd_abs_b`, `__builtin_riscv_cv_simd_abs_h`, `__builtin_riscv_cv_simd_add_b`, `__builtin_riscv_cv_simd_add_h`, `__builtin_riscv_cv_simd_add_sc_b`, `__builtin_riscv_cv_simd_add_sc_h`, `__builtin_riscv_cv_simd_and_b`, `__builtin_riscv_cv_simd_and_h`, `__builtin_riscv_cv_simd_and_sc_b`, `__builtin_riscv_cv_simd_and_sc_h`, and 132 more. They are the primary backend hooks under test.
- Notable types/data shapes: `int`. These types determine ABI width, sign-extension behavior, or floating-point mode in the generated code.

## Control Flow
The file uses a bank of compact wrappers (`foo1`, `foo2`, `foo3`, `foo4`, `foo5`, `foo6`, plus 214 additional helper/wrapper function(s)) to trigger distinct lowering paths while keeping the surrounding control flow minimal. Across the file there are 0 loop construct(s), 0 conditional(s), and 0 ternary expression(s); most functions are single-purpose probes rather than reusable runtime logic.

## Dependencies
- Effective-target gating: `{ dg-require-effective-target cv_simd }`.
- Compiler options under test: `{ dg-options "-march=rv32i_xcvsimd -mabi=ilp32" }`.
- Backend entry points: `__builtin_riscv_cv_simd_abs_b`, `__builtin_riscv_cv_simd_abs_h`, `__builtin_riscv_cv_simd_add_b`, `__builtin_riscv_cv_simd_add_h`, `__builtin_riscv_cv_simd_add_sc_b`, `__builtin_riscv_cv_simd_add_sc_h`, `__builtin_riscv_cv_simd_and_b`, `__builtin_riscv_cv_simd_and_h`, `__builtin_riscv_cv_simd_and_sc_b`, `__builtin_riscv_cv_simd_and_sc_h`.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than application code: its C bodies are compiled, preprocessed, or run under the directive set embedded in the source. At the compiler boundary it exercises target hooks through `__builtin_riscv_cv_simd_abs_b`, `__builtin_riscv_cv_simd_abs_h`, `__builtin_riscv_cv_simd_add_b`, `__builtin_riscv_cv_simd_add_h`, `__builtin_riscv_cv_simd_add_sc_b`, `__builtin_riscv_cv_simd_add_sc_h`, and related builtins. Success is consumed by follow-on harness checks including `{ dg-final { scan-assembler-times "cv\\.add\\.h" 1 } }`, `{ dg-final { scan-assembler-times "cv\\.add\\.b" 1 } }`, `{ dg-final { scan-assembler-times "cv\\.add\\.sc\\.h" 1 } }`, `{ dg-final { scan-assembler-times "cv\\.add\\.sc\\.b" 1 } }`, and additional final scans.

## Risks
- This test is sensitive to backend pattern changes: a legitimate instruction-selection refactor can break the expected scan strings even when semantics stay correct.
- Target gating is part of the contract. Changes in extension naming, effective-target predicates, or default ABI selection can silently move the test out of the intended coverage lane.
- The test is ABI-width sensitive. RV32/RV64 differences, soft-float versus hard-float selection, or type-lowering tweaks can change calling convention details and invalidate the expectation.
- Vendor-extension tests are exposed to churn in builtin spelling or availability rules, which can cause front-end and backend failures that look similar but originate in different compiler layers.

## Test/Build Signals
- Action: `{ dg-do compile }`.
- Options: `{ dg-options "-march=rv32i_xcvsimd -mabi=ilp32" }`.
- Required targets/features: `{ dg-require-effective-target cv_simd }`.
- Final verification: `{ dg-final { scan-assembler-times "cv\\.add\\.h" 1 } }`; `{ dg-final { scan-assembler-times "cv\\.add\\.b" 1 } }`; `{ dg-final { scan-assembler-times "cv\\.add\\.sc\\.h" 1 } }`; `{ dg-final { scan-assembler-times "cv\\.add\\.sc\\.b" 1 } }`; `{ dg-final { scan-assembler-times "cv\\.add\\.sci\\.h" 1 } }`; `{ dg-final { scan-assembler-times "cv\\.add\\.sci\\.b" 1 } }`; `{ dg-final { scan-assembler-times "cv\\.sub\\.h" 1 } }`; `{ dg-final { scan-assembler-times "cv\\.sub\\.b" 1 } }`; `{ dg-final { scan-assembler-times "cv\\.sub\\.sc\\.h" 1 } }`; `{ dg-final { scan-assembler-times "cv\\.sub\\.sc\\.b" 1 } }`; additional final checks omitted for brevity.

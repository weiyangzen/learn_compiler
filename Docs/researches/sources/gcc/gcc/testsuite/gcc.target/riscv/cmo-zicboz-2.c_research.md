# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/cmo-zicboz-2.c

## Purpose
Verifies lowering of RISC-V cache block management builtins to the correct `cbo.*` instructions under the matching Zicbo* extension.

## Important APIs/Data Structures
- Test entry points: `foo1`. These are the observable units the DejaGnu harness compiles or executes.
- Key builtins/intrinsics: `__builtin_riscv_zicboz_cbo_zero`. They are the primary backend hooks under test.
- Notable types/data shapes: `int`, `void`. These types determine ABI width, sign-extension behavior, or floating-point mode in the generated code.

## Control Flow
The file is organized around a single test function, `foo1`, whose body is intentionally small so one code-generation or optimization decision stays isolated. The body contains 0 loop construct(s), 0 conditional(s), and 0 ternary expression(s).

## Dependencies
- Compiler options under test: `{ dg-options "-march=rv32gc_zicboz -mabi=ilp32" }`.
- Backend entry points: `__builtin_riscv_zicboz_cbo_zero`.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than application code: its C bodies are compiled, preprocessed, or run under the directive set embedded in the source. At the compiler boundary it exercises target hooks through `__builtin_riscv_zicboz_cbo_zero`. Success is consumed by follow-on harness checks including `{ dg-final { scan-assembler-times "cbo.zero\t" 3 } }`.

## Risks
- This test is sensitive to backend pattern changes: a legitimate instruction-selection refactor can break the expected scan strings even when semantics stay correct.
- Target gating is part of the contract. Changes in extension naming, effective-target predicates, or default ABI selection can silently move the test out of the intended coverage lane.
- The test is ABI-width sensitive. RV32/RV64 differences, soft-float versus hard-float selection, or type-lowering tweaks can change calling convention details and invalidate the expectation.

## Test/Build Signals
- Action: `{ dg-do compile }`.
- Options: `{ dg-options "-march=rv32gc_zicboz -mabi=ilp32" }`.
- Final verification: `{ dg-final { scan-assembler-times "cbo.zero\t" 3 } }`.

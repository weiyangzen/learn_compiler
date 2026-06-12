# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/cv-mac-test-autogeneration.c

## Purpose
Checks lowering or availability of CORE-V extension builtins, ranging from ALU and MAC operations to SIMD operations and branch-immediate forms.

## Important APIs/Data Structures
- Test entry points: `foo0`, `foo1`. These are the observable units the DejaGnu harness compiles or executes.
- Notable types/data shapes: `int`. These types determine ABI width, sign-extension behavior, or floating-point mode in the generated code.

## Control Flow
The file uses a bank of compact wrappers (`foo0`, `foo1`) to trigger distinct lowering paths while keeping the surrounding control flow minimal. Across the file there are 0 loop construct(s), 0 conditional(s), and 0 ternary expression(s); most functions are single-purpose probes rather than reusable runtime logic.

## Dependencies
- Effective-target gating: `{ dg-require-effective-target cv_mac }`.
- Compiler options under test: `{ dg-options "-O2 -march=rv32im_xcvmac -mabi=ilp32" }`.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than application code: its C bodies are compiled, preprocessed, or run under the directive set embedded in the source. Success is consumed by follow-on harness checks including `{ dg-final { scan-assembler-times "cv\\.mac" 1 } }`, `{ dg-final { scan-assembler-times "cv\\.msu" 1 } }`.

## Risks
- This test is sensitive to backend pattern changes: a legitimate instruction-selection refactor can break the expected scan strings even when semantics stay correct.
- Target gating is part of the contract. Changes in extension naming, effective-target predicates, or default ABI selection can silently move the test out of the intended coverage lane.
- The test is ABI-width sensitive. RV32/RV64 differences, soft-float versus hard-float selection, or type-lowering tweaks can change calling convention details and invalidate the expectation.

## Test/Build Signals
- Action: `{ dg-do compile }`.
- Options: `{ dg-options "-O2 -march=rv32im_xcvmac -mabi=ilp32" }`.
- Required targets/features: `{ dg-require-effective-target cv_mac }`.
- Final verification: `{ dg-final { scan-assembler-times "cv\\.mac" 1 } }`; `{ dg-final { scan-assembler-times "cv\\.msu" 1 } }`.

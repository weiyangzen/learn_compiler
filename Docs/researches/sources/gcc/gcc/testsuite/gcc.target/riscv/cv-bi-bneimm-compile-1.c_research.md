# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/cv-bi-bneimm-compile-1.c

## Purpose
Checks lowering or availability of CORE-V extension builtins, ranging from ALU and MAC operations to SIMD operations and branch-immediate forms.

## Important APIs/Data Structures
- Test entry points: `foo1`. These are the observable units the DejaGnu harness compiles or executes.
- Key builtins/intrinsics: `__builtin_expect`. They are the primary backend hooks under test.
- Notable types/data shapes: `int`. These types determine ABI width, sign-extension behavior, or floating-point mode in the generated code.

## Control Flow
The file is organized around a single test function, `foo1`, whose body is intentionally small so one code-generation or optimization decision stays isolated. The body contains 0 loop construct(s), 0 conditional(s), and 1 ternary expression(s).

## Dependencies
- Effective-target gating: `{ dg-require-effective-target cv_bi }`.
- Skip conditions: `{ dg-skip-if "" { *-*-* }  { "-O0" } { "" } }`.
- Compiler options under test: `{ dg-options "-march=rv32i_xcvbi -mabi=ilp32" }`.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than application code: its C bodies are compiled, preprocessed, or run under the directive set embedded in the source. At the compiler boundary it exercises target hooks through `__builtin_expect`. Success is consumed by follow-on harness checks including `{ dg-final { scan-assembler-times "cv\\.bneimm\t\(\?\:t\[0-6\]\|a\[0-7\]\|s\[1-11\]\),10,\(\?\:.L\[0-9\]\)" 1 } }`.

## Risks
- This test is sensitive to backend pattern changes: a legitimate instruction-selection refactor can break the expected scan strings even when semantics stay correct.
- Target gating is part of the contract. Changes in extension naming, effective-target predicates, or default ABI selection can silently move the test out of the intended coverage lane.
- Optimization level matters here; the file already encodes exclusions for modes where the optimizer would not form the expected pattern, so pass-pipeline changes are a concrete regression risk.
- The test is ABI-width sensitive. RV32/RV64 differences, soft-float versus hard-float selection, or type-lowering tweaks can change calling convention details and invalidate the expectation.

## Test/Build Signals
- Action: `{ dg-do compile }`.
- Options: `{ dg-options "-march=rv32i_xcvbi -mabi=ilp32" }`.
- Required targets/features: `{ dg-require-effective-target cv_bi }`.
- Skip rules: `{ dg-skip-if "" { *-*-* }  { "-O0" } { "" } }`.
- Final verification: `{ dg-final { scan-assembler-times "cv\\.bneimm\t\(\?\:t\[0-6\]\|a\[0-7\]\|s\[1-11\]\),10,\(\?\:.L\[0-9\]\)" 1 } }`.

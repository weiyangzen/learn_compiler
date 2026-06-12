# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/fusion-lui-addi.c

## Purpose
Validates inline-assembly operand constraints or final code shape by matching emitted assembly against exact register-class and instruction-form expectations.

## Important APIs/Data Structures
- Test entry points: `foo`. These are the observable units the DejaGnu harness compiles or executes.
- Notable types/data shapes: `long`, `void`. These types determine ABI width, sign-extension behavior, or floating-point mode in the generated code.

## Control Flow
The file is organized around a single test function, `foo`, whose body is intentionally small so one code-generation or optimization decision stays isolated. The body contains 0 loop construct(s), 0 conditional(s), and 0 ternary expression(s).

## Dependencies
- Skip conditions: `{ dg-skip-if "" { *-*-* } { "-O0" "-O1" "-Og" "-Os" "-Oz" "-flto" } }`.
- Compiler options under test: `{ dg-options "-march=rv64gc -mabi=lp64d -mtune=sifive-p600-series -fdump-rtl-sched1" }`.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than application code: its C bodies are compiled, preprocessed, or run under the directive set embedded in the source. Success is consumed by follow-on harness checks including `{ dg-final { check-function-bodies "**" "" } }`, `{ dg-final { scan-rtl-dump "RISCV_FUSE_LUI_ADDI" "sched1" } }`.

## Risks
- This test is sensitive to backend pattern changes: a legitimate instruction-selection refactor can break the expected scan strings even when semantics stay correct.
- Target gating is part of the contract. Changes in extension naming, effective-target predicates, or default ABI selection can silently move the test out of the intended coverage lane.
- Optimization level matters here; the file already encodes exclusions for modes where the optimizer would not form the expected pattern, so pass-pipeline changes are a concrete regression risk.
- The test is ABI-width sensitive. RV32/RV64 differences, soft-float versus hard-float selection, or type-lowering tweaks can change calling convention details and invalidate the expectation.

## Test/Build Signals
- Action: `{ dg-do compile }`.
- Options: `{ dg-options "-march=rv64gc -mabi=lp64d -mtune=sifive-p600-series -fdump-rtl-sched1" }`.
- Skip rules: `{ dg-skip-if "" { *-*-* } { "-O0" "-O1" "-Og" "-Os" "-Oz" "-flto" } }`.
- Final verification: `{ dg-final { check-function-bodies "**" "" } }`; `{ dg-final { scan-rtl-dump "RISCV_FUSE_LUI_ADDI" "sched1" } }`.

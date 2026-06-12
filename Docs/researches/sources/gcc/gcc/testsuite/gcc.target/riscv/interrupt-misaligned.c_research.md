# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/interrupt-misaligned.c

## Purpose
Checks RISC-V interrupt attribute handling, including prologue/epilogue shape, return instruction selection, privilege mode variants, and corner cases such as debug, FCSR preservation, or misaligned accesses.

## Important APIs/Data Structures
- Test entry points: `interrupt`. These are the observable units the DejaGnu harness compiles or executes.
- Notable types/data shapes: `void`. These types determine ABI width, sign-extension behavior, or floating-point mode in the generated code.
- Inline-assembly constraints: `t0`. The operand classes are themselves part of the contract being validated.

## Control Flow
The file is organized around a single test function, `interrupt`, whose body is intentionally small so one code-generation or optimization decision stays isolated. The body contains 0 loop construct(s), 0 conditional(s), and 0 ternary expression(s).

## Dependencies
- Skip conditions: `{ dg-skip-if "" { *-*-* } { "-flto" } }`.
- Compiler options under test: `{ dg-options "-O2 -march=rv64gc -mabi=lp64d -fno-schedule-insns -fno-schedule-insns2" }`.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than application code: its C bodies are compiled, preprocessed, or run under the directive set embedded in the source. Success is consumed by follow-on harness checks including `{ dg-final { check-function-bodies "**" "" } }`.

## Risks
- This test is sensitive to backend pattern changes: a legitimate instruction-selection refactor can break the expected scan strings even when semantics stay correct.
- Target gating is part of the contract. Changes in extension naming, effective-target predicates, or default ABI selection can silently move the test out of the intended coverage lane.
- Optimization level matters here; the file already encodes exclusions for modes where the optimizer would not form the expected pattern, so pass-pipeline changes are a concrete regression risk.
- The test is ABI-width sensitive. RV32/RV64 differences, soft-float versus hard-float selection, or type-lowering tweaks can change calling convention details and invalidate the expectation.

## Test/Build Signals
- Action: `{ dg-do compile }`.
- Options: `{ dg-options "-O2 -march=rv64gc -mabi=lp64d -fno-schedule-insns -fno-schedule-insns2" }`.
- Skip rules: `{ dg-skip-if "" { *-*-* } { "-flto" } }`.
- Final verification: `{ dg-final { check-function-bodies "**" "" } }`.

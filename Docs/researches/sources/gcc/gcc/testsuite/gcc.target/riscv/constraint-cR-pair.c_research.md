# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/constraint-cR-pair.c

## Purpose
Validates inline-assembly operand constraints or final code shape by matching emitted assembly against exact register-class and instruction-form expectations.

## Important APIs/Data Structures
- Test entry points: `foo`. These are the observable units the DejaGnu harness compiles or executes.
- Notable types/data shapes: `void`, `int`. These types determine ABI width, sign-extension behavior, or floating-point mode in the generated code.
- Inline-assembly constraints: `cR`. The operand classes are themselves part of the contract being validated.

## Control Flow
The file is organized around a single test function, `foo`, whose body is intentionally small so one code-generation or optimization decision stays isolated. The body contains 0 loop construct(s), 0 conditional(s), and 0 ternary expression(s).

## Dependencies
- Skip conditions: `{ dg-skip-if "" { *-*-* } { "-flto" } { "" } }`.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than application code: its C bodies are compiled, preprocessed, or run under the directive set embedded in the source. Success is consumed by follow-on harness checks including `{ dg-final { check-function-bodies "**" "" } }`.

## Risks
- This test is sensitive to backend pattern changes: a legitimate instruction-selection refactor can break the expected scan strings even when semantics stay correct.
- Optimization level matters here; the file already encodes exclusions for modes where the optimizer would not form the expected pattern, so pass-pipeline changes are a concrete regression risk.

## Test/Build Signals
- Action: `{ dg-do compile }`.
- Skip rules: `{ dg-skip-if "" { *-*-* } { "-flto" } { "" } }`.
- Final verification: `{ dg-final { check-function-bodies "**" "" } }`.

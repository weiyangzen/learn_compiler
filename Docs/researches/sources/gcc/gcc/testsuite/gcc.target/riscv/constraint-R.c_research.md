# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/constraint-R.c

## Purpose
Validates inline-assembly operand constraints or final code shape by matching emitted assembly against exact register-class and instruction-form expectations.

## Important APIs/Data Structures
- Test entry points: `foo`, `foo2`. These are the observable units the DejaGnu harness compiles or executes.
- Notable types/data shapes: `void`, `int`, `long long`. These types determine ABI width, sign-extension behavior, or floating-point mode in the generated code.
- Inline-assembly constraints: `R`. The operand classes are themselves part of the contract being validated.

## Control Flow
The file uses a bank of compact wrappers (`foo`, `foo2`) to trigger distinct lowering paths while keeping the surrounding control flow minimal. Across the file there are 0 loop construct(s), 0 conditional(s), and 0 ternary expression(s); most functions are single-purpose probes rather than reusable runtime logic.

## Dependencies
- Skip conditions: `{ dg-skip-if "" { *-*-* } { "-flto" } { "" } }`.
- Compiler options under test: `{ dg-additional-options "-std=gnu99" }`.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than application code: its C bodies are compiled, preprocessed, or run under the directive set embedded in the source. Success is consumed by follow-on harness checks including `{ dg-final { check-function-bodies "**" "" } }`.

## Risks
- This test is sensitive to backend pattern changes: a legitimate instruction-selection refactor can break the expected scan strings even when semantics stay correct.
- Optimization level matters here; the file already encodes exclusions for modes where the optimizer would not form the expected pattern, so pass-pipeline changes are a concrete regression risk.

## Test/Build Signals
- Action: `{ dg-do compile }`.
- Options: `{ dg-additional-options "-std=gnu99" }`.
- Skip rules: `{ dg-skip-if "" { *-*-* } { "-flto" } { "" } }`.
- Final verification: `{ dg-final { check-function-bodies "**" "" } }`.

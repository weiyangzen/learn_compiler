# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/fmaxf.c

## Purpose
Checks floating-point compare, min/max, conversion, or status-flag code generation on RISC-V, with emphasis on IEEE/trapping corner cases and exact helper or instruction selection.

## Important APIs/Data Structures
- Test entry points: `fmaxf`. These are the observable units the DejaGnu harness compiles or executes.
- Key builtins/intrinsics: `__builtin_fmaxf`. They are the primary backend hooks under test.
- Notable types/data shapes: `float`. These types determine ABI width, sign-extension behavior, or floating-point mode in the generated code.

## Control Flow
The file is organized around a single test function, `fmaxf`, whose body is intentionally small so one code-generation or optimization decision stays isolated. The body contains 0 loop construct(s), 0 conditional(s), and 0 ternary expression(s).

## Dependencies
- Effective-target gating: `{ dg-require-effective-target hard_float }`.
- Compiler options under test: `{ dg-options "-fno-finite-math-only -fsigned-zeros -fno-signaling-nans -dp" }`.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than application code: its C bodies are compiled, preprocessed, or run under the directive set embedded in the source. At the compiler boundary it exercises target hooks through `__builtin_fmaxf`. Success is consumed by follow-on harness checks including `{ dg-final { scan-assembler-not "\ttail\tfmaxf\t" } }`, `{ dg-final { scan-assembler-not "\tfge\\.s\t" } }`, `{ dg-final { scan-assembler "\tfmax\\.s\t\[^\n\]* fmaxsf3\n" } }`.

## Risks
- This test is sensitive to backend pattern changes: a legitimate instruction-selection refactor can break the expected scan strings even when semantics stay correct.
- Target gating is part of the contract. Changes in extension naming, effective-target predicates, or default ABI selection can silently move the test out of the intended coverage lane.

## Test/Build Signals
- Action: `{ dg-do compile }`.
- Options: `{ dg-options "-fno-finite-math-only -fsigned-zeros -fno-signaling-nans -dp" }`.
- Required targets/features: `{ dg-require-effective-target hard_float }`.
- Final verification: `{ dg-final { scan-assembler-not "\ttail\tfmaxf\t" } }`; `{ dg-final { scan-assembler-not "\tfge\\.s\t" } }`; `{ dg-final { scan-assembler "\tfmax\\.s\t\[^\n\]* fmaxsf3\n" } }`.

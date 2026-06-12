# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/fold-mem-offsets-2.c

## Purpose
Checks address computation folding, ensuring the backend combines memory offsets into the addressing form that RISC-V patterns are supposed to recognize.

## Important APIs/Data Structures
- Test entry points: `foo`. These are the observable units the DejaGnu harness compiles or executes.
- Notable types/data shapes: `void`, `int`. These types determine ABI width, sign-extension behavior, or floating-point mode in the generated code.

## Control Flow
The file is organized around a single test function, `foo`, whose body is intentionally small so one code-generation or optimization decision stays isolated. The body contains 0 loop construct(s), 0 conditional(s), and 0 ternary expression(s).

## Dependencies
- Compiler options under test: `{ dg-options "-O2 -ffold-mem-offsets" }`.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than application code: its C bodies are compiled, preprocessed, or run under the directive set embedded in the source. Success is consumed by follow-on harness checks including `{ dg-final { scan-assembler-not "lw\t.*,-.*\\(.*\\)" } }`, `{ dg-final { scan-assembler-not "sw\t.*,-.*\\(.*\\)" } }`.

## Risks
- This test is sensitive to backend pattern changes: a legitimate instruction-selection refactor can break the expected scan strings even when semantics stay correct.
- Target gating is part of the contract. Changes in extension naming, effective-target predicates, or default ABI selection can silently move the test out of the intended coverage lane.

## Test/Build Signals
- Action: `{ dg-do compile }`.
- Options: `{ dg-options "-O2 -ffold-mem-offsets" }`.
- Final verification: `{ dg-final { scan-assembler-not "lw\t.*,-.*\\(.*\\)" } }`; `{ dg-final { scan-assembler-not "sw\t.*,-.*\\(.*\\)" } }`.

# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/interrupt-rnmi.c

## Purpose
Checks RISC-V interrupt attribute handling, including prologue/epilogue shape, return instruction selection, privilege mode variants, and corner cases such as debug, FCSR preservation, or misaligned accesses.

## Important APIs/Data Structures
- Test entry points: `__attribute__`. These are the observable units the DejaGnu harness compiles or executes.
- Notable types/data shapes: `void`. These types determine ABI width, sign-extension behavior, or floating-point mode in the generated code.

## Control Flow
The file is organized around a single test function, `__attribute__`, whose body is intentionally small so one code-generation or optimization decision stays isolated. The body contains 0 loop construct(s), 0 conditional(s), and 0 ternary expression(s).

## Dependencies
- Compiler options under test: `{ dg-options "-march=rv32gc_smrnmi" { target { rv32 } } }`; `{ dg-options "-march=rv64gc_smrnmi" { target { rv64 } } }`.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than application code: its C bodies are compiled, preprocessed, or run under the directive set embedded in the source. Success is consumed by follow-on harness checks including `{ dg-final { scan-assembler {\mmnret} } }`.

## Risks
- This test is sensitive to backend pattern changes: a legitimate instruction-selection refactor can break the expected scan strings even when semantics stay correct.
- Target gating is part of the contract. Changes in extension naming, effective-target predicates, or default ABI selection can silently move the test out of the intended coverage lane.
- The test is ABI-width sensitive. RV32/RV64 differences, soft-float versus hard-float selection, or type-lowering tweaks can change calling convention details and invalidate the expectation.

## Test/Build Signals
- Action: `{ dg-do compile }`.
- Options: `{ dg-options "-march=rv32gc_smrnmi" { target { rv32 } } }`; `{ dg-options "-march=rv64gc_smrnmi" { target { rv64 } } }`.
- Final verification: `{ dg-final { scan-assembler {\mmnret} } }`.

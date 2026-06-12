# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/flattened-struct-abi-2.c

## Purpose
Acts as a negative compile test that checks front-end diagnostics for invalid target usage, unsupported attributes, or malformed builtin calls.

## Important APIs/Data Structures
- Test entry points: `f`. These are the observable units the DejaGnu harness compiles or executes.
- Notable types/data shapes: `int`, `float`, `void`. These types determine ABI width, sign-extension behavior, or floating-point mode in the generated code.

## Control Flow
The file is organized around a single test function, `f`, whose body is intentionally small so one code-generation or optimization decision stays isolated. The body contains 0 loop construct(s), 0 conditional(s), and 0 ternary expression(s).

## Dependencies
- Compiler options under test: `{ dg-options "-march=rv32gc -mabi=ilp32d" }`.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than application code: its C bodies are compiled, preprocessed, or run under the directive set embedded in the source.

## Risks
- This test is sensitive to backend pattern changes: a legitimate instruction-selection refactor can break the expected scan strings even when semantics stay correct.
- Target gating is part of the contract. Changes in extension naming, effective-target predicates, or default ABI selection can silently move the test out of the intended coverage lane.
- The test is ABI-width sensitive. RV32/RV64 differences, soft-float versus hard-float selection, or type-lowering tweaks can change calling convention details and invalidate the expectation.

## Test/Build Signals
- Action: `{ dg-do compile }`.
- Options: `{ dg-options "-march=rv32gc -mabi=ilp32d" }`.
- Diagnostics: 1 expected warning annotation(s).

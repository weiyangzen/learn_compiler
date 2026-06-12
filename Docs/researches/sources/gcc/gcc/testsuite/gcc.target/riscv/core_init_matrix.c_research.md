# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/core_init_matrix.c

## Purpose
Targets an optimization pass regression around extend/shift simplification or dead-code elimination, using compact helper patterns that are easy for RTL or GIMPLE dumps to recognize.

## Important APIs/Data Structures
- Test entry points: `core_init_matrix`. These are the observable units the DejaGnu harness compiles or executes.
- Notable types/data shapes: `void`, `short`, `int`. These types determine ABI width, sign-extension behavior, or floating-point mode in the generated code.

## Control Flow
The file is organized around a single test function, `core_init_matrix`, whose body is intentionally small so one code-generation or optimization decision stays isolated. The body contains 2 loop construct(s), 0 conditional(s), and 0 ternary expression(s).

## Dependencies
- Compiler options under test: `{ dg-options "-O2 -fdump-rtl-ext_dce" }`.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than application code: its C bodies are compiled, preprocessed, or run under the directive set embedded in the source. Success is consumed by follow-on harness checks including `{ dg-final { scan-rtl-dump {Successfully transformed} "ext_dce" } }`.

## Risks
- This test is sensitive to backend pattern changes: a legitimate instruction-selection refactor can break the expected scan strings even when semantics stay correct.
- Target gating is part of the contract. Changes in extension naming, effective-target predicates, or default ABI selection can silently move the test out of the intended coverage lane.

## Test/Build Signals
- Action: `{ dg-do compile }`.
- Options: `{ dg-options "-O2 -fdump-rtl-ext_dce" }`.
- Final verification: `{ dg-final { scan-rtl-dump {Successfully transformed} "ext_dce" } }`.

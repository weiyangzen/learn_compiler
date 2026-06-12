# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/ext-dce-2.c

## Purpose
Targets an optimization pass regression around extend/shift simplification or dead-code elimination, using compact helper patterns that are easy for RTL or GIMPLE dumps to recognize.

## Important APIs/Data Structures
- Test entry points: `execute_function_todo`. These are the observable units the DejaGnu harness compiles or executes.
- External state: `cfun`. The file uses these declarations to keep code generation visible without needing full definitions in the test source.
- Notable types/data shapes: `long`, `int`, `size_t`, `void`. These types determine ABI width, sign-extension behavior, or floating-point mode in the generated code.

## Control Flow
The file is organized around a single test function, `execute_function_todo`, whose body is intentionally small so one code-generation or optimization decision stays isolated. The body contains 0 loop construct(s), 1 conditional(s), and 0 ternary expression(s).

## Dependencies
- Compiler options under test: `{ dg-options "-O2 -fdump-rtl-ext_dce" }`.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than application code: its C bodies are compiled, preprocessed, or run under the directive set embedded in the source. Success is consumed by follow-on harness checks including `{ dg-final { scan-rtl-dump "Successfully transformed to:" "ext_dce" } }`.

## Risks
- This test is sensitive to backend pattern changes: a legitimate instruction-selection refactor can break the expected scan strings even when semantics stay correct.
- Target gating is part of the contract. Changes in extension naming, effective-target predicates, or default ABI selection can silently move the test out of the intended coverage lane.
- The test is ABI-width sensitive. RV32/RV64 differences, soft-float versus hard-float selection, or type-lowering tweaks can change calling convention details and invalidate the expectation.

## Test/Build Signals
- Action: `{ dg-do compile { target rv64 } }`.
- Options: `{ dg-options "-O2 -fdump-rtl-ext_dce" }`.
- Final verification: `{ dg-final { scan-rtl-dump "Successfully transformed to:" "ext_dce" } }`.

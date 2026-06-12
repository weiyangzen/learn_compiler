# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/bitint-32-on-rv64.c

## Purpose
Checks the RISC-V ABI and language support for C23 `_BitInt`, covering size, alignment, calling convention, and RV32/RV64 differences.

## Important APIs/Data Structures
- Test entry points: `_BitInt`. These are the observable units the DejaGnu harness compiles or executes.
- Notable types/data shapes: `_BitInt(32)`, `_BitInt(16)`, `void`. These types determine ABI width, sign-extension behavior, or floating-point mode in the generated code.

## Control Flow
The file is organized around a single test function, `_BitInt`, whose body is intentionally small so one code-generation or optimization decision stays isolated. The body contains 0 loop construct(s), 0 conditional(s), and 0 ternary expression(s).

## Dependencies
- Skip conditions: `{ dg-skip-if "" { *-*-* } { "-flto" "-O0"} }`.
- Compiler options under test: `{ dg-additional-options "-march=rv64gc -mabi=lp64d -std=c23 -O -fno-stack-clash-protection -g -fpie -mcmodel=medlow -fno-section-anchors" }`.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than application code: its C bodies are compiled, preprocessed, or run under the directive set embedded in the source. Success is consumed by follow-on harness checks including `{ dg-final { check-function-bodies "**" "" } }`.

## Risks
- This test is sensitive to backend pattern changes: a legitimate instruction-selection refactor can break the expected scan strings even when semantics stay correct.
- Optimization level matters here; the file already encodes exclusions for modes where the optimizer would not form the expected pattern, so pass-pipeline changes are a concrete regression risk.
- The test is ABI-width sensitive. RV32/RV64 differences, soft-float versus hard-float selection, or type-lowering tweaks can change calling convention details and invalidate the expectation.

## Test/Build Signals
- Action: `{ dg-do compile { target bitint } }`.
- Options: `{ dg-additional-options "-march=rv64gc -mabi=lp64d -std=c23 -O -fno-stack-clash-protection -g -fpie -mcmodel=medlow -fno-section-anchors" }`.
- Skip rules: `{ dg-skip-if "" { *-*-* } { "-flto" "-O0"} }`.
- Final verification: `{ dg-final { check-function-bodies "**" "" } }`.

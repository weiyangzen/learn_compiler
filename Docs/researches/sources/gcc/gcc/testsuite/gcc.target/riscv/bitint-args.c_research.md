# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/bitint-args.c

## Purpose
Checks the RISC-V ABI and language support for C23 `_BitInt`, covering size, alignment, calling convention, and RV32/RV64 differences.

## Important APIs/Data Structures
- Macros and generated helpers: `CHECK_ARG`. These shape the repeated test patterns and reduce handwritten duplication.
- Notable types/data shapes: `void`. These types determine ABI width, sign-extension behavior, or floating-point mode in the generated code.

## Control Flow
The file has no standalone executable control flow. Its logic is encoded in preprocessor macros that stamp out helper functions in including tests.

## Dependencies
- Skip conditions: `{ dg-skip-if "" { *-*-* } { "-flto" "-O0"} }`.
- Compiler options under test: `{ dg-additional-options "-march=rv64gc -mabi=lp64d -std=c23 -O -fno-stack-clash-protection -g" }`.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than application code: its C bodies are compiled, preprocessed, or run under the directive set embedded in the source. Success is consumed by follow-on harness checks including `{ dg-final { check-function-bodies "**" "" } }`.

## Risks
- This test is sensitive to backend pattern changes: a legitimate instruction-selection refactor can break the expected scan strings even when semantics stay correct.
- Optimization level matters here; the file already encodes exclusions for modes where the optimizer would not form the expected pattern, so pass-pipeline changes are a concrete regression risk.
- The test is ABI-width sensitive. RV32/RV64 differences, soft-float versus hard-float selection, or type-lowering tweaks can change calling convention details and invalidate the expectation.

## Test/Build Signals
- Action: `{ dg-do compile { target bitint } }`.
- Options: `{ dg-additional-options "-march=rv64gc -mabi=lp64d -std=c23 -O -fno-stack-clash-protection -g" }`.
- Skip rules: `{ dg-skip-if "" { *-*-* } { "-flto" "-O0"} }`.
- Final verification: `{ dg-final { check-function-bodies "**" "" } }`.

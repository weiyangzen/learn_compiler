# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/cpymem-32-ooo.c

## Purpose
Exercises RISC-V `memcpy` expansion decisions, checking when the compiler should inline block-copy sequences versus emit a library call or tuned copy loop.

## Important APIs/Data Structures
- Key builtins/intrinsics: `__builtin_assume_aligned`, `__builtin_memcpy`. They are the primary backend hooks under test.
- Macros and generated helpers: `COPY_ALIGNED_N`, `COPY_N`. These shape the repeated test patterns and reduce handwritten duplication.
- Notable types/data shapes: `void`, `long`. These types determine ABI width, sign-extension behavior, or floating-point mode in the generated code.

## Control Flow
The file has no standalone executable control flow. Its logic is encoded in preprocessor macros that stamp out helper functions in including tests.

## Dependencies
- Effective-target gating: `{ dg-require-effective-target rv32 }`.
- Skip conditions: `{ dg-skip-if "" { *-*-* } {"-O0" "-Os" "-Og" "-Oz" "-flto" } }`.
- Compiler options under test: `{ dg-options "-march=rv32gc -mabi=ilp32d -mtune=generic-ooo" }`.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than application code: its C bodies are compiled, preprocessed, or run under the directive set embedded in the source. At the compiler boundary it exercises target hooks through `__builtin_assume_aligned`, `__builtin_memcpy`. Success is consumed by follow-on harness checks including `{ dg-final { check-function-bodies "**" "" } }`.

## Risks
- This test is sensitive to backend pattern changes: a legitimate instruction-selection refactor can break the expected scan strings even when semantics stay correct.
- Target gating is part of the contract. Changes in extension naming, effective-target predicates, or default ABI selection can silently move the test out of the intended coverage lane.
- Optimization level matters here; the file already encodes exclusions for modes where the optimizer would not form the expected pattern, so pass-pipeline changes are a concrete regression risk.
- The test is ABI-width sensitive. RV32/RV64 differences, soft-float versus hard-float selection, or type-lowering tweaks can change calling convention details and invalidate the expectation.

## Test/Build Signals
- Action: `{ dg-do compile }`.
- Options: `{ dg-options "-march=rv32gc -mabi=ilp32d -mtune=generic-ooo" }`.
- Required targets/features: `{ dg-require-effective-target rv32 }`.
- Skip rules: `{ dg-skip-if "" { *-*-* } {"-O0" "-Os" "-Og" "-Oz" "-flto" } }`.
- Final verification: `{ dg-final { check-function-bodies "**" "" } }`.

# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/bitint-alignments.c

## Purpose
Executes a runtime ABI/layout check for C23 `_BitInt` support on RISC-V, validating that the compiler chooses the expected size or alignment rules at execution time.

## Important APIs/Data Structures
- Test entry points: `calc_alignof`, `main`. These are the observable units the DejaGnu harness compiles or executes.
- Key builtins/intrinsics: `__builtin_abort`. They are the primary backend hooks under test.
- Macros and generated helpers: `CHECK_ALIGNMENT`. These shape the repeated test patterns and reduce handwritten duplication.
- Notable types/data shapes: `long`, `int`, `__int128_t`, `long long`, `short`, `char`, `void`. These types determine ABI width, sign-extension behavior, or floating-point mode in the generated code.

## Control Flow
Execution is centered on `main`, which evaluates a sequence of assertions and calls `__builtin_abort` on mismatch. The helper functions feed deterministic values into that validation path; the file contains 0 loop construct(s), 6 conditional(s), and 0 ternary expression(s).

## Dependencies
- Compiler options under test: `{ dg-additional-options "-std=c23" }`.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than application code: its C bodies are compiled, preprocessed, or run under the directive set embedded in the source. At the compiler boundary it exercises target hooks through `__builtin_abort`.

## Risks
- This test is sensitive to backend pattern changes: a legitimate instruction-selection refactor can break the expected scan strings even when semantics stay correct.
- The test is ABI-width sensitive. RV32/RV64 differences, soft-float versus hard-float selection, or type-lowering tweaks can change calling convention details and invalidate the expectation.
- Runtime variants rely on deterministic evaluation and `__builtin_abort`; if undefined behavior or environment-sensitive assumptions sneak in, failures become harder to diagnose than pure assembly-scan tests.

## Test/Build Signals
- Action: `{ dg-do run { target bitint } }`.
- Options: `{ dg-additional-options "-std=c23" }`.

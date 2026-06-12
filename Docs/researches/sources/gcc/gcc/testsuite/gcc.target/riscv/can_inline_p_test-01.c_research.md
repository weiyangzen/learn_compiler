# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/can_inline_p_test-01.c

## Purpose
Exercises target-specific inlining rules for RISC-V vector code, ensuring calls are not inlined across incompatible target attribute boundaries.

## Important APIs/Data Structures
- Test entry points: `__attribute__`, `bar`. These are the observable units the DejaGnu harness compiles or executes.
- Notable types/data shapes: `int`. These types determine ABI width, sign-extension behavior, or floating-point mode in the generated code.
- Headers consumed: `riscv_vector.h`. These headers expose target-specific intrinsic declarations or standard types used by the test.

## Control Flow
The file uses a bank of compact wrappers (`__attribute__`, `bar`) to trigger distinct lowering paths while keeping the surrounding control flow minimal. Across the file there are 0 loop construct(s), 0 conditional(s), and 0 ternary expression(s); most functions are single-purpose probes rather than reusable runtime logic.

## Dependencies
- Header dependencies: `riscv_vector.h`.
- Skip conditions: `{ dg-skip-if "" { *-*-* } {"-O0" "-O1" "-Og" ""} }`.
- Compiler options under test: `{ dg-options "-march=rv64gc -mabi=lp64d -fdump-tree-einline-details" }`.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than application code: its C bodies are compiled, preprocessed, or run under the directive set embedded in the source. Its main compiler-facing integration is through target headers such as `riscv_vector.h`. Success is consumed by follow-on harness checks including `{ dg-final { scan-tree-dump {not inlinable: bar/\d+ -> foo/\d+, target specific option mismatch} "einline" } }`, `{ dg-final { scan-tree-dump-not {\(inlined\)} "einline" } }`.

## Risks
- This test is sensitive to backend pattern changes: a legitimate instruction-selection refactor can break the expected scan strings even when semantics stay correct.
- Target gating is part of the contract. Changes in extension naming, effective-target predicates, or default ABI selection can silently move the test out of the intended coverage lane.
- Optimization level matters here; the file already encodes exclusions for modes where the optimizer would not form the expected pattern, so pass-pipeline changes are a concrete regression risk.
- The test is ABI-width sensitive. RV32/RV64 differences, soft-float versus hard-float selection, or type-lowering tweaks can change calling convention details and invalidate the expectation.

## Test/Build Signals
- Action: `{ dg-do compile }`.
- Options: `{ dg-options "-march=rv64gc -mabi=lp64d -fdump-tree-einline-details" }`.
- Skip rules: `{ dg-skip-if "" { *-*-* } {"-O0" "-O1" "-Og" ""} }`.
- Final verification: `{ dg-final { scan-tree-dump {not inlinable: bar/\d+ -> foo/\d+, target specific option mismatch} "einline" } }`; `{ dg-final { scan-tree-dump-not {\(inlined\)} "einline" } }`.

# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/compare-debug-1.c

## Purpose
Exercises compare-debug stability, making sure RISC-V optimization decisions remain consistent when GCC recompiles with debug-comparison enabled.

## Important APIs/Data Structures
- Test entry points: `foo`. These are the observable units the DejaGnu harness compiles or executes.
- Key builtins/intrinsics: `__builtin_printf`. They are the primary backend hooks under test.
- Notable types/data shapes: `void`. These types determine ABI width, sign-extension behavior, or floating-point mode in the generated code.

## Control Flow
The file is organized around a single test function, `foo`, whose body is intentionally small so one code-generation or optimization decision stays isolated. The body contains 1 loop construct(s), 0 conditional(s), and 0 ternary expression(s).

## Dependencies
- Compiler options under test: `{ dg-options "-O -fno-tree-ch --param=max-completely-peel-times=0 -march=rv64imv -mabi=lp64d -fcompare-debug" }`.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than application code: its C bodies are compiled, preprocessed, or run under the directive set embedded in the source. At the compiler boundary it exercises target hooks through `__builtin_printf`.

## Risks
- This test is sensitive to backend pattern changes: a legitimate instruction-selection refactor can break the expected scan strings even when semantics stay correct.
- Target gating is part of the contract. Changes in extension naming, effective-target predicates, or default ABI selection can silently move the test out of the intended coverage lane.
- The test is ABI-width sensitive. RV32/RV64 differences, soft-float versus hard-float selection, or type-lowering tweaks can change calling convention details and invalidate the expectation.

## Test/Build Signals
- Action: `{ dg-do compile }`.
- Options: `{ dg-options "-O -fno-tree-ch --param=max-completely-peel-times=0 -march=rv64imv -mabi=lp64d -fcompare-debug" }`.

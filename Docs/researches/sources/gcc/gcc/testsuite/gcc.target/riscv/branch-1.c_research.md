# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/branch-1.c

## Purpose
Provides a focused RISC-V GCC testsuite regression case that drives one backend behavior, builtin expansion, ABI rule, or optimization decision and then validates the result through directives or assembly scans.

## Important APIs/Data Structures
- Test entry points: `f`, `f2`, `f3`, `f4`, `f5`, `f6`. These are the observable units the DejaGnu harness compiles or executes.
- Notable types/data shapes: `void`, `long long`. These types determine ABI width, sign-extension behavior, or floating-point mode in the generated code.

## Control Flow
The file uses a bank of compact wrappers (`f`, `f2`, `f3`, `f4`, `f5`, `f6`) to trigger distinct lowering paths while keeping the surrounding control flow minimal. Across the file there are 0 loop construct(s), 6 conditional(s), and 0 ternary expression(s); most functions are single-purpose probes rather than reusable runtime logic.

## Dependencies
- Skip conditions: `{ dg-skip-if "" { *-*-* } { "-O0" "-Og" "-O1" } }`.
- Compiler options under test: `{ dg-options "-march=rv64gc -mabi=lp64" }`.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than application code: its C bodies are compiled, preprocessed, or run under the directive set embedded in the source. Success is consumed by follow-on harness checks including `{ dg-final { scan-assembler-times "slli\t" 2 } }`, `{ dg-final { scan-assembler-times "srai\t" 2 } }`, `{ dg-final { scan-assembler-times "srli\t" 3 } }`, `{ dg-final { scan-assembler-times "andi\t" 3 } }`, and additional final scans.

## Risks
- This test is sensitive to backend pattern changes: a legitimate instruction-selection refactor can break the expected scan strings even when semantics stay correct.
- Target gating is part of the contract. Changes in extension naming, effective-target predicates, or default ABI selection can silently move the test out of the intended coverage lane.
- Optimization level matters here; the file already encodes exclusions for modes where the optimizer would not form the expected pattern, so pass-pipeline changes are a concrete regression risk.
- The test is ABI-width sensitive. RV32/RV64 differences, soft-float versus hard-float selection, or type-lowering tweaks can change calling convention details and invalidate the expectation.

## Test/Build Signals
- Action: `{ dg-do compile }`.
- Options: `{ dg-options "-march=rv64gc -mabi=lp64" }`.
- Skip rules: `{ dg-skip-if "" { *-*-* } { "-O0" "-Og" "-O1" } }`.
- Final verification: `{ dg-final { scan-assembler-times "slli\t" 2 } }`; `{ dg-final { scan-assembler-times "srai\t" 2 } }`; `{ dg-final { scan-assembler-times "srli\t" 3 } }`; `{ dg-final { scan-assembler-times "andi\t" 3 } }`; `{ dg-final { scan-assembler-times "\tli\t" 3 } }`; `{ dg-final { scan-assembler-not "addi\t" } }`; `{ dg-final { scan-assembler-not "and\t" } }`.

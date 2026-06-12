# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/cset-sext-thead-rtl.c

## Purpose
Provides a focused RISC-V GCC testsuite regression case that drives one backend behavior, builtin expansion, ABI rule, or optimization decision and then validates the result through directives or assembly scans.

## Important APIs/Data Structures
- Test entry points: `__RTL`. These are the observable units the DejaGnu harness compiles or executes.
- Notable types/data shapes: `int`, `long`. These types determine ABI width, sign-extension behavior, or floating-point mode in the generated code.

## Control Flow
The file is organized around a single test function, `__RTL`, whose body is intentionally small so one code-generation or optimization decision stays isolated. The body contains 0 loop construct(s), 0 conditional(s), and 0 ternary expression(s).

## Dependencies
- Effective-target gating: `{ dg-require-effective-target rv64 }`.
- Skip conditions: `{ dg-skip-if "" { *-*-* } { "-O0" "-Og" "-flto" } }`.
- Compiler options under test: `{ dg-options "-march=rv64gc_xtheadcondmov -mtune=thead-c906 -mbranch-cost=1 -fdump-rtl-ce1" }`.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than application code: its C bodies are compiled, preprocessed, or run under the directive set embedded in the source. Success is consumed by follow-on harness checks including `{ dg-final { scan-rtl-dump-times "if-conversion succeeded through noce_try_cmove_arith" 1 "ce1" } }`, `{ dg-final { scan-assembler-times "\\ssnez\\s" 1 } }`, `{ dg-final { scan-assembler-times "\\s(?:th\\.mveqz|th\\.mvnez)\\s" 1 } }`, `{ dg-final { scan-assembler-not "\\s(?:beq|bne)\\s" } }`.

## Risks
- This test is sensitive to backend pattern changes: a legitimate instruction-selection refactor can break the expected scan strings even when semantics stay correct.
- Target gating is part of the contract. Changes in extension naming, effective-target predicates, or default ABI selection can silently move the test out of the intended coverage lane.
- Optimization level matters here; the file already encodes exclusions for modes where the optimizer would not form the expected pattern, so pass-pipeline changes are a concrete regression risk.
- The test is ABI-width sensitive. RV32/RV64 differences, soft-float versus hard-float selection, or type-lowering tweaks can change calling convention details and invalidate the expectation.

## Test/Build Signals
- Action: `{ dg-do compile { target { ! riscv_abi_e } } }`.
- Options: `{ dg-options "-march=rv64gc_xtheadcondmov -mtune=thead-c906 -mbranch-cost=1 -fdump-rtl-ce1" }`.
- Required targets/features: `{ dg-require-effective-target rv64 }`.
- Skip rules: `{ dg-skip-if "" { *-*-* } { "-O0" "-Og" "-flto" } }`.
- Final verification: `{ dg-final { scan-rtl-dump-times "if-conversion succeeded through noce_try_cmove_arith" 1 "ce1" } }`; `{ dg-final { scan-assembler-times "\\ssnez\\s" 1 } }`; `{ dg-final { scan-assembler-times "\\s(?:th\\.mveqz|th\\.mvnez)\\s" 1 } }`; `{ dg-final { scan-assembler-not "\\s(?:beq|bne)\\s" } }`.

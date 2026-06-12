# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/fix.c

## Purpose
Checks floating-point compare, min/max, conversion, or status-flag code generation on RISC-V, with emphasis on IEEE/trapping corner cases and exact helper or instruction selection.

## Important APIs/Data Structures
- Test entry points: `foo`, `foo_1`, `foo_2`, `foo_3`. These are the observable units the DejaGnu harness compiles or executes.
- Notable types/data shapes: `int`, `double`, `float`. These types determine ABI width, sign-extension behavior, or floating-point mode in the generated code.

## Control Flow
The file uses a bank of compact wrappers (`foo`, `foo_1`, `foo_2`, `foo_3`) to trigger distinct lowering paths while keeping the surrounding control flow minimal. Across the file there are 0 loop construct(s), 0 conditional(s), and 0 ternary expression(s); most functions are single-purpose probes rather than reusable runtime logic.

## Dependencies
- Skip conditions: `{ dg-skip-if "" { *-*-* }  { "-O0" } }`.
- Compiler options under test: `{ dg-options "-march=rv64gc -mabi=lp64d" }`.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than application code: its C bodies are compiled, preprocessed, or run under the directive set embedded in the source. Success is consumed by follow-on harness checks including `{ dg-final { scan-assembler-times {\mfcvt.w.d} 1 } }`, `{ dg-final { scan-assembler-times {\mfcvt.w.s} 1 } }`, `{ dg-final { scan-assembler-times {\mfcvt.wu.d} 1 } }`, `{ dg-final { scan-assembler-times {\mfcvt.wu.s} 1 } }`, and additional final scans.

## Risks
- This test is sensitive to backend pattern changes: a legitimate instruction-selection refactor can break the expected scan strings even when semantics stay correct.
- Target gating is part of the contract. Changes in extension naming, effective-target predicates, or default ABI selection can silently move the test out of the intended coverage lane.
- Optimization level matters here; the file already encodes exclusions for modes where the optimizer would not form the expected pattern, so pass-pipeline changes are a concrete regression risk.
- The test is ABI-width sensitive. RV32/RV64 differences, soft-float versus hard-float selection, or type-lowering tweaks can change calling convention details and invalidate the expectation.

## Test/Build Signals
- Action: `{ dg-do compile }`.
- Options: `{ dg-options "-march=rv64gc -mabi=lp64d" }`.
- Skip rules: `{ dg-skip-if "" { *-*-* }  { "-O0" } }`.
- Final verification: `{ dg-final { scan-assembler-times {\mfcvt.w.d} 1 } }`; `{ dg-final { scan-assembler-times {\mfcvt.w.s} 1 } }`; `{ dg-final { scan-assembler-times {\mfcvt.wu.d} 1 } }`; `{ dg-final { scan-assembler-times {\mfcvt.wu.s} 1 } }`; `{ dg-final { scan-assembler-not "\\ssext.w\\s" } }`.

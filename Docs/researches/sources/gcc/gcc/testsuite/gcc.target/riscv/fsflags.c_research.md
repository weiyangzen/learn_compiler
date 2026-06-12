# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/fsflags.c

## Purpose
Checks floating-point compare, min/max, conversion, or status-flag code generation on RISC-V, with emphasis on IEEE/trapping corner cases and exact helper or instruction selection.

## Important APIs/Data Structures
- Test entry points: `foo1`, `foo2`. These are the observable units the DejaGnu harness compiles or executes.
- Key builtins/intrinsics: `__builtin_riscv_fsflags`. They are the primary backend hooks under test.
- Notable types/data shapes: `void`, `int`. These types determine ABI width, sign-extension behavior, or floating-point mode in the generated code.

## Control Flow
The file uses a bank of compact wrappers (`foo1`, `foo2`) to trigger distinct lowering paths while keeping the surrounding control flow minimal. Across the file there are 0 loop construct(s), 0 conditional(s), and 0 ternary expression(s); most functions are single-purpose probes rather than reusable runtime logic.

## Dependencies
- Effective-target gating: `{ dg-require-effective-target hard_float }`.
- Compiler options under test: `{ dg-options "-O" }`.
- Backend entry points: `__builtin_riscv_fsflags`.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than application code: its C bodies are compiled, preprocessed, or run under the directive set embedded in the source. At the compiler boundary it exercises target hooks through `__builtin_riscv_fsflags`. Success is consumed by follow-on harness checks including `{ dg-final { scan-assembler-times "fsflags\t" 1 } }`, `{ dg-final { scan-assembler-times "fsflagsi\t" 1 } }`.

## Risks
- This test is sensitive to backend pattern changes: a legitimate instruction-selection refactor can break the expected scan strings even when semantics stay correct.
- Target gating is part of the contract. Changes in extension naming, effective-target predicates, or default ABI selection can silently move the test out of the intended coverage lane.

## Test/Build Signals
- Action: `{ dg-do compile }`.
- Options: `{ dg-options "-O" }`.
- Required targets/features: `{ dg-require-effective-target hard_float }`.
- Final verification: `{ dg-final { scan-assembler-times "fsflags\t" 1 } }`; `{ dg-final { scan-assembler-times "fsflagsi\t" 1 } }`.

# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/fclass.c

## Purpose
Checks floating-point classification lowering so GCC uses the RISC-V `fclass` instruction instead of flag-sensitive status-register sequences.

## Important APIs/Data Structures
- Test entry points: `d_isfinite`, `d_isnormal`, `d_isinf`, `f_isfinite`, `f_isnormal`, `f_isinf`. These are the observable units the DejaGnu harness compiles or executes.
- Key builtins/intrinsics: `__builtin_isfinite`, `__builtin_isinf`, `__builtin_isnormal`. They are the primary backend hooks under test.
- Notable types/data shapes: `int`, `double`, `float`. These types determine ABI width, sign-extension behavior, or floating-point mode in the generated code.

## Control Flow
The file uses a bank of compact wrappers (`d_isfinite`, `d_isnormal`, `d_isinf`, `f_isfinite`, `f_isnormal`, `f_isinf`) to trigger distinct lowering paths while keeping the surrounding control flow minimal. Across the file there are 0 loop construct(s), 0 conditional(s), and 0 ternary expression(s); most functions are single-purpose probes rather than reusable runtime logic.

## Dependencies
- Effective-target gating: `{ dg-require-effective-target hard_float }`.
- Compiler options under test: `{ dg-options "-march=rv64gc -mabi=lp64d  -ftrapping-math" { target { rv64 } } }`; `{ dg-options "-march=rv32gc -mabi=ilp32d -ftrapping-math" { target { rv32 } } }`.
- Backend entry points: `__builtin_isfinite`, `__builtin_isinf`, `__builtin_isnormal`.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than application code: its C bodies are compiled, preprocessed, or run under the directive set embedded in the source. At the compiler boundary it exercises target hooks through `__builtin_isfinite`, `__builtin_isinf`, `__builtin_isnormal`. Success is consumed by follow-on harness checks including `{ dg-final { scan-assembler-not   {\mfrflags}  } }`, `{ dg-final { scan-assembler-not   {\mfsflags}  } }`, `{ dg-final { scan-assembler-times {\tfclass} 6 } }`.

## Risks
- This test is sensitive to backend pattern changes: a legitimate instruction-selection refactor can break the expected scan strings even when semantics stay correct.
- Target gating is part of the contract. Changes in extension naming, effective-target predicates, or default ABI selection can silently move the test out of the intended coverage lane.
- The test is ABI-width sensitive. RV32/RV64 differences, soft-float versus hard-float selection, or type-lowering tweaks can change calling convention details and invalidate the expectation.

## Test/Build Signals
- Action: `{ dg-do compile }`.
- Options: `{ dg-options "-march=rv64gc -mabi=lp64d  -ftrapping-math" { target { rv64 } } }`; `{ dg-options "-march=rv32gc -mabi=ilp32d -ftrapping-math" { target { rv32 } } }`.
- Required targets/features: `{ dg-require-effective-target hard_float }`.
- Final verification: `{ dg-final { scan-assembler-not   {\mfrflags}  } }`; `{ dg-final { scan-assembler-not   {\mfsflags}  } }`; `{ dg-final { scan-assembler-times {\tfclass} 6 } }`.

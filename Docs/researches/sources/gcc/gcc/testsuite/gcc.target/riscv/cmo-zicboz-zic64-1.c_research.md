# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/cmo-zicboz-zic64-1.c

## Purpose
Checks cache-management operation lowering for the relevant Zicbo* extension and validates the exact instruction mnemonics in the final assembly.

## Important APIs/Data Structures
- Test entry points: `clear_buf_123`, `clear_buf_128`. These are the observable units the DejaGnu harness compiles or executes.
- Key builtins/intrinsics: `__builtin_assume_aligned`, `__builtin_memset`. They are the primary backend hooks under test.
- Notable types/data shapes: `int`, `void`. These types determine ABI width, sign-extension behavior, or floating-point mode in the generated code.

## Control Flow
The file uses a bank of compact wrappers (`clear_buf_123`, `clear_buf_128`) to trigger distinct lowering paths while keeping the surrounding control flow minimal. Across the file there are 0 loop construct(s), 0 conditional(s), and 0 ternary expression(s); most functions are single-purpose probes rather than reusable runtime logic.

## Dependencies
- Skip conditions: `{ dg-skip-if "" { *-*-* } {"-O0" "-Os" "-Og" "-Oz" "-flto" } }`.
- Compiler options under test: `{ dg-options "-march=rv32gc_zic64b_zicboz" { target { rv32 } } }`; `{ dg-options "-march=rv64gc_zic64b_zicboz" { target { rv64 } } }`.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than application code: its C bodies are compiled, preprocessed, or run under the directive set embedded in the source. At the compiler boundary it exercises target hooks through `__builtin_assume_aligned`, `__builtin_memset`. Success is consumed by follow-on harness checks including `{ dg-final { scan-assembler-times "cbo\.zero\t" 3 } }`, `{ dg-final { scan-assembler-times "addi\ta\[0-9\]+,a\[0-9\]+,64" 1 } }`, `{ dg-final { scan-assembler-times "sd\t" 7 { target { rv64 } } } }`, `{ dg-final { scan-assembler-times "sw\t" 14 { target { rv32 } } } }`, and additional final scans.

## Risks
- This test is sensitive to backend pattern changes: a legitimate instruction-selection refactor can break the expected scan strings even when semantics stay correct.
- Target gating is part of the contract. Changes in extension naming, effective-target predicates, or default ABI selection can silently move the test out of the intended coverage lane.
- Optimization level matters here; the file already encodes exclusions for modes where the optimizer would not form the expected pattern, so pass-pipeline changes are a concrete regression risk.
- The test is ABI-width sensitive. RV32/RV64 differences, soft-float versus hard-float selection, or type-lowering tweaks can change calling convention details and invalidate the expectation.

## Test/Build Signals
- Action: `{ dg-do compile { target { ! riscv_abi_e } } }`.
- Options: `{ dg-options "-march=rv32gc_zic64b_zicboz" { target { rv32 } } }`; `{ dg-options "-march=rv64gc_zic64b_zicboz" { target { rv64 } } }`.
- Skip rules: `{ dg-skip-if "" { *-*-* } {"-O0" "-Os" "-Og" "-Oz" "-flto" } }`.
- Final verification: `{ dg-final { scan-assembler-times "cbo\.zero\t" 3 } }`; `{ dg-final { scan-assembler-times "addi\ta\[0-9\]+,a\[0-9\]+,64" 1 } }`; `{ dg-final { scan-assembler-times "sd\t" 7 { target { rv64 } } } }`; `{ dg-final { scan-assembler-times "sw\t" 14 { target { rv32 } } } }`; `{ dg-final { scan-assembler-times "sh\t" 1 } }`; `{ dg-final { scan-assembler-times "sb\t" 1 } }`.

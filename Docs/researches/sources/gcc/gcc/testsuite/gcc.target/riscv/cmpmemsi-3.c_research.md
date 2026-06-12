# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/cmpmemsi-3.c

## Purpose
Exercises RISC-V `memcmp` expansion decisions, checking when the compiler should inline fixed-size compare sequences versus fall back to a library call.

## Important APIs/Data Structures
- Key builtins/intrinsics: `__builtin_assume_aligned`, `__builtin_memcmp`. They are the primary backend hooks under test.
- Macros and generated helpers: `MY_MEM_CMP_ALIGNED_CONST_N`, `MY_MEM_CMP_ALIGNED_N`, `aligned32`. These shape the repeated test patterns and reduce handwritten duplication.
- Notable types/data shapes: `char`, `int`. These types determine ABI width, sign-extension behavior, or floating-point mode in the generated code.
- Headers consumed: `stddef.h`. These headers expose target-specific intrinsic declarations or standard types used by the test.

## Control Flow
The file has no standalone executable control flow. Its logic is encoded in preprocessor macros that stamp out helper functions in including tests.

## Dependencies
- Header dependencies: `stddef.h`.
- Skip conditions: `{ dg-skip-if "" { *-*-* } { "-O0" "-Os" "-Og" "-Oz" } }`.
- Compiler options under test: `{ dg-options "-march=rv32gc_zbb" { target { rv32 } } }`; `{ dg-options "-march=rv64gc_zbb" { target { rv64 } } }`.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than application code: its C bodies are compiled, preprocessed, or run under the directive set embedded in the source. At the compiler boundary it exercises target hooks through `__builtin_assume_aligned`, `__builtin_memcmp`. Success is consumed by follow-on harness checks including `{ dg-final { scan-assembler-not "\t(call|tail)\tmemcmp" } }`.

## Risks
- This test is sensitive to backend pattern changes: a legitimate instruction-selection refactor can break the expected scan strings even when semantics stay correct.
- Target gating is part of the contract. Changes in extension naming, effective-target predicates, or default ABI selection can silently move the test out of the intended coverage lane.
- Optimization level matters here; the file already encodes exclusions for modes where the optimizer would not form the expected pattern, so pass-pipeline changes are a concrete regression risk.
- The test is ABI-width sensitive. RV32/RV64 differences, soft-float versus hard-float selection, or type-lowering tweaks can change calling convention details and invalidate the expectation.

## Test/Build Signals
- Action: `{ dg-do compile { target { ! riscv_abi_e } } }`.
- Options: `{ dg-options "-march=rv32gc_zbb" { target { rv32 } } }`; `{ dg-options "-march=rv64gc_zbb" { target { rv64 } } }`.
- Skip rules: `{ dg-skip-if "" { *-*-* } { "-O0" "-Os" "-Og" "-Oz" } }`.
- Final verification: `{ dg-final { scan-assembler-not "\t(call|tail)\tmemcmp" } }`.

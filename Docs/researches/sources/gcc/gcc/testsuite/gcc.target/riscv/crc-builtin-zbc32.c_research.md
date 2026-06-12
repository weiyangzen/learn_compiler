# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/crc-builtin-zbc32.c

## Purpose
Verifies that CRC idioms or builtins map to the expected RISC-V bitmanip or crypto instructions, and that the backend preserves target-specific instruction selection across RV32 and RV64 cases.

## Important APIs/Data Structures
- Test entry points: `crc8_data8`, `crc16_data8`, `crc16_data16`. These are the observable units the DejaGnu harness compiles or executes.
- Key builtins/intrinsics: `__builtin_crc16_data16`, `__builtin_crc16_data8`, `__builtin_crc8_data8`. They are the primary backend hooks under test.
- Notable types/data shapes: `int8_t`, `int16_t`. These types determine ABI width, sign-extension behavior, or floating-point mode in the generated code.
- Headers consumed: `stdint-gcc.h`. These headers expose target-specific intrinsic declarations or standard types used by the test.

## Control Flow
The file uses a bank of compact wrappers (`crc8_data8`, `crc16_data8`, `crc16_data16`) to trigger distinct lowering paths while keeping the surrounding control flow minimal. Across the file there are 0 loop construct(s), 0 conditional(s), and 0 ternary expression(s); most functions are single-purpose probes rather than reusable runtime logic.

## Dependencies
- Header dependencies: `stdint-gcc.h`.
- Compiler options under test: `{ dg-options "-march=rv32gc_zbc" }`.
- Backend entry points: `__builtin_crc16_data16`, `__builtin_crc16_data8`, `__builtin_crc8_data8`.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than application code: its C bodies are compiled, preprocessed, or run under the directive set embedded in the source. At the compiler boundary it exercises target hooks through `__builtin_crc16_data16`, `__builtin_crc16_data8`, `__builtin_crc8_data8`. Success is consumed by follow-on harness checks including `{ dg-final { scan-assembler-times "clmul\t" 6 } }`.

## Risks
- This test is sensitive to backend pattern changes: a legitimate instruction-selection refactor can break the expected scan strings even when semantics stay correct.
- Target gating is part of the contract. Changes in extension naming, effective-target predicates, or default ABI selection can silently move the test out of the intended coverage lane.
- The test is ABI-width sensitive. RV32/RV64 differences, soft-float versus hard-float selection, or type-lowering tweaks can change calling convention details and invalidate the expectation.

## Test/Build Signals
- Action: `{ dg-do compile { target { rv32 && { ! riscv_abi_e } } } }`.
- Options: `{ dg-options "-march=rv32gc_zbc" }`.
- Final verification: `{ dg-final { scan-assembler-times "clmul\t" 6 } }`.

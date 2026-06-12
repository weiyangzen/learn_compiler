# Research: sources/gcc/gcc/testsuite/gcc.target/x86_64/abi/test_passing_structs.c

## Purpose
- Validates struct argument classification, including register-passed and memory-passed cases.

## Important APIs/Data Structures
- Primary functions or helpers in this file: `check_struct_passing1`, `check_struct_passing2`, `check_struct_passing3`, `check_struct_passing4`, `check_struct_passing5`, `check_struct_passing6`, `check_struct_passing7`, `check_struct_passing8`.
- Important data structures or type shells: `IntegerRegisters`, `FloatRegisters`, `int_struct`, `long_struct`, `long2_struct`, `long3_struct`, `is`, `m128_struct`.

## Control Flow
- main populates expected integer/SSE register mirrors, clears the hardware state, and invokes check functions through WRAP_CALL.
- Each checker validates either register placement or the expected stack slot layout for memory-passed aggregates.

## Dependencies
- Includes: `"defines.h"`, `"args.h"`, `<complex.h>`.
- This helper is consumed by neighboring ABI tests rather than normally being run on its own.
- The code assumes an x86-64 environment and uses target-specific scalar/vector types and register-capture helpers when present.

## Integration Points
- Belongs to gcc.target/x86_64/abi, where the same baseline headers and asm wrappers are reused across many ABI classification tests.
- Its assertions or declarations feed directly into GCC testsuite pass/fail status, so failures usually indicate a calling-convention or layout regression rather than application logic breakage.

## Risks
- The test encodes the SysV x86-64 ABI quite literally, so changes in register capture helpers or target feature gating can produce widespread failures.
- Aggregate layout/classification tests are brittle around padding, packed fields, and optional feature macros such as CHECK_M64_M128 or CHECK_LONG_DOUBLE.

## Test/Build Signals
- No file-local dg-* directive; this source acts as a shared helper.

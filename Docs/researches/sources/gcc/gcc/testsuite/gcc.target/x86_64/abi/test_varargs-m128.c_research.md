# Research: sources/gcc/gcc/testsuite/gcc.target/x86_64/abi/test_varargs-m128.c

## Purpose
- Checks variadic handling when __m128 values participate in the argument list.

## Important APIs/Data Structures
- Primary functions or helpers in this file: `test_m128_varargs`, `main`.
- Important data structures or type shells: `IntegerRegisters`, `FloatRegisters`, `holds`.
- Locally defined macros/constants include `assert`, `compare`, `def_check_int_passing_varargs`.

## Control Flow
- main populates expected integer/SSE register mirrors, clears the hardware state, and invokes check functions through WRAP_CALL.
- Each checker validates either register placement or the expected stack slot layout for memory-passed aggregates.

## Dependencies
- Includes: `<stdio.h>`, `"defines.h"`, `"macros.h"`, `"args.h"`.
- This helper is consumed by neighboring ABI tests rather than normally being run on its own.
- The code assumes an x86-64 environment and uses target-specific scalar/vector types and register-capture helpers when present.

## Integration Points
- Belongs to gcc.target/x86_64/abi, where the same baseline headers and asm wrappers are reused across many ABI classification tests.
- Its assertions or declarations feed directly into GCC testsuite pass/fail status, so failures usually indicate a calling-convention or layout regression rather than application logic breakage.

## Risks
- The test encodes the SysV x86-64 ABI quite literally, so changes in register capture helpers or target feature gating can produce widespread failures.
- These tests prove retrieved values, not the full hidden ABI state, so they are strong smoke tests but not exhaustive debugger-level validations.

## Test/Build Signals
- No file-local dg-* directive; this source acts as a shared helper.

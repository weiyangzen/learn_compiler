# Research: sources/gcc/gcc/testsuite/gcc.target/x86_64/abi/test_struct_returning.c

## Purpose
- Builds a large matrix of structs to verify INTEGER/SSE/X87/MEM return classification.

## Important APIs/Data Structures
- Primary functions or helpers in this file: `I`, `check_300`, `check_400`, `D`, `check_all`, `main`.
- Important data structures or type shells: `IntegerRegisters`, `FloatRegisters`, `S_`, `containing`, `escapes`, `is`, `changing`, `could`.
- Locally defined macros/constants include `assert`, `xmm0f`, `xmm0d`, `xmm1f`, `xmm1d`, `D`, `D`, `D`.

## Control Flow
- main clears the register snapshots, calls each test function through WRAP_RET, and compares both the language-level result and captured return registers.
- The file is organized as many tiny return helpers so each ABI class can be checked in isolation.

## Dependencies
- Includes: `<stdio.h>`, `"defines.h"`, `"macros.h"`, `"args.h"`.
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

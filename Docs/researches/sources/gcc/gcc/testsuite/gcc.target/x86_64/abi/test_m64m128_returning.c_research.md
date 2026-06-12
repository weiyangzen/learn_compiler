# Research: sources/gcc/gcc/testsuite/gcc.target/x86_64/abi/test_m64m128_returning.c

## Purpose
- Checks MMX/SSE vector return-value handling for __m64 and __m128.

## Important APIs/Data Structures
- Primary functions or helpers in this file: `fun_test_returning___m64`, `fun_test_returning___m128`, `main`.
- Important data structures or type shells: `IntegerRegisters`, `FloatRegisters`.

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

## Test/Build Signals
- No file-local dg-* directive; this source acts as a shared helper.

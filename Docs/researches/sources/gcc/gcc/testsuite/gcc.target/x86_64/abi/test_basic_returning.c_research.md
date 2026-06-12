# Research: sources/gcc/gcc/testsuite/gcc.target/x86_64/abi/test_basic_returning.c

## Purpose
- Checks where basic scalar return values are materialized when a function returns to the caller.

## Important APIs/Data Structures
- Primary functions or helpers in this file: `fun_test_returning_char`, `fun_test_returning_short`, `fun_test_returning_int`, `fun_test_returning_long`, `fun_test_returning_long_long`, `fun_test_returning_float`, `fun_test_returning_double`, `fun_test_returning_long_double`.
- Locally defined macros/constants include `def_test_returning_type_xmm`.

## Control Flow
- main clears the register snapshots, calls each test function through WRAP_RET, and compares both the language-level result and captured return registers.
- The file is organized as many tiny return helpers so each ABI class can be checked in isolation.

## Dependencies
- Includes: `"defines.h"`, `"macros.h"`, `"args.h"`.
- This helper is consumed by neighboring ABI tests rather than normally being run on its own.
- The code assumes an x86-64 environment and uses target-specific scalar/vector types and register-capture helpers when present.

## Integration Points
- Belongs to gcc.target/x86_64/abi, where the same baseline headers and asm wrappers are reused across many ABI classification tests.
- Its assertions or declarations feed directly into GCC testsuite pass/fail status, so failures usually indicate a calling-convention or layout regression rather than application logic breakage.

## Risks
- The test encodes the SysV x86-64 ABI quite literally, so changes in register capture helpers or target feature gating can produce widespread failures.
- The checks are intentionally baseline-oriented and need coordinated updates if target defaults or optional scalar/vector coverage change.

## Test/Build Signals
- No file-local dg-* directive; this source acts as a shared helper.

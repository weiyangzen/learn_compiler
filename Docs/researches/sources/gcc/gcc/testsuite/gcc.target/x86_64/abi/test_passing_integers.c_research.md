# Research: sources/gcc/gcc/testsuite/gcc.target/x86_64/abi/test_passing_integers.c

## Purpose
- Validates register and stack passing for integer and pointer-like scalar types.

## Important APIs/Data Structures
- Primary functions or helpers in this file: `fun_check_int_passing_int6_values`, `fun_check_int_passing_int6_regs`, `fun_check_int_passing_int12_values`, `fun_check_int_passing_int12_regs`, `fun_check_int_passing_long6_values`, `fun_check_int_passing_long6_regs`, `fun_check_int_passing_long12_values`, `fun_check_int_passing_long12_regs`.
- Important data structures or type shells: `IntegerRegisters`, `FloatRegisters`, `holds`.
- Locally defined macros/constants include `def_check_int_passing6`, `def_check_int_passing12`.

## Control Flow
- main populates expected integer/SSE register mirrors, clears the hardware state, and invokes check functions through WRAP_CALL.
- Each checker validates either register placement or the expected stack slot layout for memory-passed aggregates.

## Dependencies
- Includes: `"defines.h"`, `"macros.h"`, `"args.h"`.
- This helper is consumed by neighboring ABI tests rather than normally being run on its own.
- The code assumes an x86-64 environment and uses target-specific scalar/vector types and register-capture helpers when present.

## Integration Points
- Belongs to gcc.target/x86_64/abi, where the same baseline headers and asm wrappers are reused across many ABI classification tests.
- Its assertions or declarations feed directly into GCC testsuite pass/fail status, so failures usually indicate a calling-convention or layout regression rather than application logic breakage.

## Risks
- The test encodes the SysV x86-64 ABI quite literally, so changes in register capture helpers or target feature gating can produce widespread failures.

## Test/Build Signals
- No file-local dg-* directive; this source acts as a shared helper.

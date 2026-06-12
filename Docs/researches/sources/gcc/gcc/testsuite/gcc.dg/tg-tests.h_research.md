# Research: sources/gcc/gcc/testsuite/gcc.dg/tg-tests.h

## Purpose
This file is a GCC testsuite case for `tg-tests.h` focused on type-generic macro fixtures. It is exercised through the `gcc.dg` DejaGnu harness using inline directives in the source. Top-level source comments describe the intent as Test various type-generic builtins by calling "main_tests()".. It provides reusable macro machinery that other type-generic tests depend on rather than acting as a standalone runtime program. The visible callable surface centers on __attribute__.

## Important APIs/data structures
- Functions declared or defined in the file: __attribute__.
- Macro definitions that shape generated variants or assertions: FP_NAN, FP_INFINITE, FP_NORMAL, FP_SUBNORMAL, FP_ZERO, fpclassify.
- Builtin or TM-specific entry points referenced directly: __builtin_fpclassify, __builtin_isunordered, __builtin_abort, __builtin_isnan, __builtin_isnanf, __builtin_isnanl, __builtin_isinf, __builtin_isinff, __builtin_isinfl, __builtin_isinf_sign, __builtin_isnormal, __builtin_isfinite, and 12 more.

## Control flow
Control enters through __attribute__ when the testcase needs executable code. Visible statement structure includes 40 `if`, 1 `return`. Runtime checks collapse failure handling into `abort`, so any wrong fold or transformation becomes an immediate harness failure.

## Dependencies
Preprocessor dependencies are encoded through local macros such as FP_NAN, FP_INFINITE, FP_NORMAL, FP_SUBNORMAL, FP_ZERO, fpclassify. Builtin semantics are required for __builtin_fpclassify, __builtin_isunordered, __builtin_abort, __builtin_isnan, __builtin_isnanf, __builtin_isnanl, __builtin_isinf, __builtin_isinff, __builtin_isinfl, __builtin_isinf_sign, and 14 more. Beyond those details, the source is mostly self-contained and relies on standard `gcc.dg` directive processing.

## Integration points
The source path `sources/gcc/gcc/testsuite/gcc.dg/tg-tests.h` integrates through the standard `gcc.dg` testsuite driver rather than a standalone build system target.

## Risks
Builtin folding or TM lowering behavior is part of the contract, making the file sensitive to front-end and middle-end refactors. The general risk is regression drift in the narrow historical behavior the testcase was written to preserve.

## Test/build signals
Build/test signal summary: 166 source lines, 5583 bytes, macro fixture coverage, builtin or TM coverage, type-generic macro fixtures.

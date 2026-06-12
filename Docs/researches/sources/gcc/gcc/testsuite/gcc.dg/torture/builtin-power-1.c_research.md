# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/builtin-power-1.c

## Purpose
This test targets GCC builtin expansion or constant-folding behavior for `builtin-power-1.c`. It verifies that front-end recognition and middle-end lowering agree with the documented semantics for the builtin or builtin family used here.

## Important APIs/Data Structures
Important APIs are the builtin entry points visible in the file, especially none beyond the translation unit itself, plus any local helper functions that stop the optimizer from trivializing the test. Functions: `PROTOTYPE`, `main`. Macros: `C99CODE`, `C99CODE`, `PROTOTYPE`, `PROTOTYPE2`, `ROOT_ROOT`, `POW_ROOT`, `ROOT_POW`, `POW_POW`, `ROOT_X_ROOT`, `POW_X_POW`.

## Control Flow
Control flow is usually minimal: values are prepared as constants or volatiles, the builtin is evaluated once or in a small set of cases, and the result is checked either by runtime `abort`/return codes or by dump and link-time scans.

## Dependencies
Direct includes: `../builtins-config.h`. Local test helpers: `../builtins-config.h`.

## Integration Points
Integration points include builtin folding in the front end, math library fallback decisions, target runtime availability, and DejaGnu directives that examine dumps, assembler, or link behavior. Relevant DejaGnu hooks include `dg-do link `, `dg-options "-ffast-math" `.

## Risks
Risks include over-aggressive constant folding, wrong libcall selection, missed special cases like NaN or signed zero handling, and target-specific ABI mismatches for builtin return values.

## Test/Build Signals
This file is exercised in `link` mode. Signals depend on the file: some use `dg-do run`, others use `dg-do compile` or `dg-do link`, and many add `dg-final` scans over dumps or the generated assembler to make optimizer behavior observable.

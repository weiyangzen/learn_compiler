# Research: sources/gcc/gcc/testsuite/gcc.dg/dfp/Wtraditional-conversion-2.c

## Purpose
This file is a GCC testsuite case for decimal floating-point parsing and code generation. It uses struct definitions and references, pointer or function-pointer types, decimal floating-point types to keep the stimulus small while forcing the compiler to exercise the `Wtraditional-conversion-2.c` scenario.

## Important APIs/Data Structures
- Named types: struct s
- Function definitions: g
- Function declarations only: fsi, fd32, fd64, fd128, void
- Top-level objects or constants: signed int si; unsigned int ui; _Decimal32 d32; _Decimal64 d64
- Attributes/keywords under test: _Decimal32, _Decimal64, _Decimal128

## Control Flow
The file defines 1 function(s) and each body is essentially straight-line, using the declarations solely to force compilation and debug emission.

## Dependencies
- Depends on GCC testsuite `dg-*` machinery to compile the file with specific options and validate the result.

## Integration Points
- Integration stays narrow: the file is a reduced reproduction fed directly into GCC testsuite compilation and result scanning.

## Risks
- Diagnostic expectations can break on harmless wording changes, making the test sensitive to front-end message churn.

## Test/Build Signals
- /* { dg-do compile } */
- /* { dg-options "-Wtraditional-conversion" } */
- Expected diagnostics: 18 directive(s) annotate warnings/errors/bogus diagnostics inline.

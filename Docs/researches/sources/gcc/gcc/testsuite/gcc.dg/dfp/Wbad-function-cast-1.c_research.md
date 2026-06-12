# Research: sources/gcc/gcc/testsuite/gcc.dg/dfp/Wbad-function-cast-1.c

## Purpose
This file is a GCC testsuite case for decimal floating-point parsing and code generation. It uses decimal floating-point types to keep the stimulus small while forcing the compiler to exercise the `Wbad-function-cast-1.c` scenario.

## Important APIs/Data Structures
- Function definitions: foo
- Function declarations only: if1, if2, if3, rf1, rf2, rf3, rf4, rf5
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
- /* { dg-options "-Wbad-function-cast" } */
- Expected diagnostics: 7 directive(s) annotate warnings/errors/bogus diagnostics inline.

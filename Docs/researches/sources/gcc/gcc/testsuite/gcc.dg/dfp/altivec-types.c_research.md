# Research: sources/gcc/gcc/testsuite/gcc.dg/dfp/altivec-types.c

## Purpose
This file is a GCC testsuite case for decimal floating-point parsing and code generation. It uses decimal floating-point types to keep the stimulus small while forcing the compiler to exercise the `altivec-types.c` scenario.

## Important APIs/Data Structures
- Top-level objects or constants: __vector _Decimal32 vd32; __vector _Decimal64 vd64; __vector _Decimal128 vd128
- Attributes/keywords under test: _Decimal32, _Decimal64, _Decimal128

## Control Flow
There is no meaningful runtime path. The file relies on declarations, definitions, or initializers at file scope so the compiler must encode the targeted language construct in diagnostics or debug info.

## Dependencies
- Depends on GCC testsuite `dg-*` machinery to compile the file with specific options and validate the result.

## Integration Points
- Integration stays narrow: the file is a reduced reproduction fed directly into GCC testsuite compilation and result scanning.

## Risks
- Diagnostic expectations can break on harmless wording changes, making the test sensitive to front-end message churn.

## Test/Build Signals
- /* { dg-do compile { target powerpc*-*-linux* } } */
- /* { dg-options "-maltivec" } */
- /* { dg-do compile { target powerpc*-*-linux* } } */
- /* { dg-require-effective-target powerpc_altivec } */
- Expected diagnostics: 3 directive(s) annotate warnings/errors/bogus diagnostics inline.

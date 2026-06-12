# Research: sources/gcc/gcc/testsuite/gcc.dg/deprecated-4.c

## Purpose
This file is a GCC testsuite case for deprecated attribute diagnostics. It uses enum declarations, struct definitions and references, union layout or access, typedef resolution to keep the stimulus small while forcing the compiler to exercise the `deprecated-4.c` scenario.

## Important APIs/Data Structures
- Named types: struct SS1, struct __attribute__, struct SS2
- Typedef surface: INT1a
- Function definitions: f2, f4, func1, func2
- Function declarations only: __attribute__, f1, f3, f5, f6
- Top-level objects or constants: typedef INT1 INT1a; INT1 should_be_unavailable; INT1a should_not_be_deprecated; int g1
- Attributes/keywords under test: __attribute__

## Control Flow
The file defines 4 function(s). Control flow is still compact, with 2 `if`, 6 `return`, which keeps the test focused on emitted metadata rather than runtime behavior.

## Dependencies
- Depends on GCC testsuite `dg-*` machinery to compile the file with specific options and validate the result.

## Integration Points
- Integrates with the diagnostic subsystem through expected warning text rather than code generation alone.

## Risks
- Diagnostic expectations can break on harmless wording changes, making the test sensitive to front-end message churn.

## Test/Build Signals
- /* { dg-do compile } */
- /* { dg-options "-Wdeprecated-declarations" } */
- /* { dg-warning "'y' is deprecated: Bad y" "y" { target *-*-* } .-1 } */
- /* { dg-warning "'g2' is deprecated: Please avoid g2" "g2" { target *-*-* } .-2 }  */
- Expected diagnostics: 23 directive(s) annotate warnings/errors/bogus diagnostics inline.

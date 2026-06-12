# Research: sources/gcc/gcc/testsuite/gcc.test-framework/dg-do-assemble-exp-P.c

## Purpose
This file is a GCC test-framework self-test for the `dg-do assemble` mode and object-file production. The `expected PASS` suffix in `dg-do-assemble-exp-P.c` tells the surrounding harness what outcome the directive combination should produce.

## Important APIs/Data Structures
The important API surface is the embedded directive set: do, do-assemble-exp-, final, prms-id. Code-level behavior is carried by tiny helpers such as `main`, usually only to trigger or avoid one diagnostic or runtime outcome.

## Control Flow
Compilation or assembly is the real action, and the trailing `dg-final` commands inspect side effects such as emitted files or generated output streams.

## Dependencies
These tests depend on the GCC DejaGNU directive parser, target-selector evaluation, and the harness naming convention consumed by `test-framework.awk`. Some files also rely on `abort`, `printf`, or preprocessed assembly handling.

## Integration Points
Each source file is paired with the `gcc.test-framework` driver and AWK summary checker. Together they validate that directive semantics, selector expressions, xfail handling, artifact probes, and stdout matching behave exactly as GCC expects.

## Risks
The files intentionally encode harness edge cases, so even benign changes to diagnostic wording, output file naming, or selector evaluation can flip the expected result. Because the program bodies are tiny, most failures point to the harness rather than to frontend code generation.

## Test/Build Signals
Test/build signals come from `expected PASS` plus directives such as /* { dg-final { if [file exists dg-do-assemble-exp-P.o] \{	} } */; /* { dg-final {     pass "dg-do-assemble-exp-P.c (assemble: produce .o test)"	} } */; /* { dg-final { \} else \{					} } */; /* { dg-final {     fail "dg-do-assemble-exp-P.c (assemble: produce .o test)"	} } */. The surrounding AWK summary script treats the filename suffix as the oracle.

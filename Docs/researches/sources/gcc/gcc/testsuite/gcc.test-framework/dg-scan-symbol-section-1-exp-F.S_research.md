# Research: sources/gcc/gcc/testsuite/gcc.test-framework/dg-scan-symbol-section-1-exp-F.S

## Purpose
This file is a GCC test-framework self-test for the `scan-symbol-section` final directive on preprocessed assembly. The `expected FAIL` suffix in `dg-scan-symbol-section-1-exp-F.S` tells the surrounding harness what outcome the directive combination should produce.

## Important APIs/Data Structures
The important API surface is the embedded directive set: do, final, scan-symbol-section-. The assembly variants use symbol names and section directives as the data structure under test rather than executable control flow.

## Control Flow
There is no algorithmic control flow here. Instead, the file declares symbols in specific sections so the DejaGNU final action can validate how the preprocessed assembly is interpreted.

## Dependencies
These tests depend on the GCC DejaGNU directive parser, target-selector evaluation, and the harness naming convention consumed by `test-framework.awk`. Some files also rely on `abort`, `printf`, or preprocessed assembly handling.

## Integration Points
Each source file is paired with the `gcc.test-framework` driver and AWK summary checker. Together they validate that directive semantics, selector expressions, xfail handling, artifact probes, and stdout matching behave exactly as GCC expects.

## Risks
The files intentionally encode harness edge cases, so even benign changes to diagnostic wording, output file naming, or selector evaluation can flip the expected result. Because the program bodies are tiny, most failures point to the harness rather than to frontend code generation.

## Test/Build Signals
Test/build signals come from `expected FAIL` plus directives such as // { dg-final { scan-symbol-section "dg-scan-symbol-section-1-exp-F.i" {^_test_symbol_.*$} {nomatch} } }. The surrounding AWK summary script treats the filename suffix as the oracle.

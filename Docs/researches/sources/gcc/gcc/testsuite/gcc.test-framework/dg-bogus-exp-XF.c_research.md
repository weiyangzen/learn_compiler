# Research: sources/gcc/gcc/testsuite/gcc.test-framework/dg-bogus-exp-XF.c

## Purpose
This file is a GCC test-framework self-test for the `dg-bogus` directive for diagnostics that must not appear. The `expected XFAIL` suffix in `dg-bogus-exp-XF.c` tells the surrounding harness what outcome the directive combination should produce.

## Important APIs/Data Structures
The important API surface is the embedded directive set: bogus, excess-errors, options, prms-id. Code-level behavior is carried by tiny helpers such as `main`, usually only to trigger or avoid one diagnostic or runtime outcome.

## Control Flow
The source body is deliberately minimal so the harness directive is the dominant behavior. Any control flow that exists serves only to produce a predictable compile, run, warning, or error result.

## Dependencies
These tests depend on the GCC DejaGNU directive parser, target-selector evaluation, and the harness naming convention consumed by `test-framework.awk`. Some files also rely on `abort`, `printf`, or preprocessed assembly handling.

## Integration Points
Each source file is paired with the `gcc.test-framework` driver and AWK summary checker. Together they validate that directive semantics, selector expressions, xfail handling, artifact probes, and stdout matching behave exactly as GCC expects.

## Risks
The files intentionally encode harness edge cases, so even benign changes to diagnostic wording, output file naming, or selector evaluation can flip the expected result. Because the program bodies are tiny, most failures point to the harness rather than to frontend code generation.

## Test/Build Signals
Test/build signals come from `expected XFAIL` plus directives such as /* Test the tester; previously part of gcc.misc-tests/dg-9.c.  */; /* { dg-prms-id 42 } */; /* { dg-options "-Wall" } */; main (int argc, char *argv[]) {	/* { dg-bogus "return type" "bogus pass test" { xfail *-*-* } } */. The surrounding AWK summary script treats the filename suffix as the oracle.

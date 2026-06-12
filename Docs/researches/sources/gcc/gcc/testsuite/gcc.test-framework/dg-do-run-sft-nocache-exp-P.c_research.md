# Research: sources/gcc/gcc/testsuite/gcc.test-framework/dg-do-run-sft-nocache-exp-P.c

## Purpose
This file is a GCC test-framework self-test for the plain `dg-do run` execution path. The `expected PASS` suffix in `dg-do-run-sft-nocache-exp-P.c` tells the surrounding harness what outcome the directive combination should produce.

## Important APIs/Data Structures
The important API surface is the embedded directive set: do, options, shouldfail. Code-level behavior is carried by tiny helpers such as `main`, usually only to trigger or avoid one diagnostic or runtime outcome.

## Control Flow
The control flow is intentionally trivial: `main` either returns zero or calls `abort`, letting the directive semantics rather than the program logic determine whether the test should pass.

## Dependencies
These tests depend on the GCC DejaGNU directive parser, target-selector evaluation, and the harness naming convention consumed by `test-framework.awk`. Some files also rely on `abort`, `printf`, or preprocessed assembly handling.

## Integration Points
Each source file is paired with the `gcc.test-framework` driver and AWK summary checker. Together they validate that directive semantics, selector expressions, xfail handling, artifact probes, and stdout matching behave exactly as GCC expects.

## Risks
The files intentionally encode harness edge cases, so even benign changes to diagnostic wording, output file naming, or selector evaluation can flip the expected result. Because the program bodies are tiny, most failures point to the harness rather than to frontend code generation.

## Test/Build Signals
Test/build signals come from `expected PASS` plus directives such as /* { dg-do run } */; /* { dg-options "-DDEFINED" } */; /* { dg-shouldfail "comment" { def_nocache } { "*" } { "" } } */. The surrounding AWK summary script treats the filename suffix as the oracle.

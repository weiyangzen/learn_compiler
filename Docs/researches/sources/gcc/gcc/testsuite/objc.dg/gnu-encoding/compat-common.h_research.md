# Research: sources/gcc/gcc/testsuite/objc.dg/gnu-encoding/compat-common.h

## Purpose
This header supplies debug-printing and portable complex-number helper macros for the GNU Objective-C encoding tests. It centralizes pass/fail accounting so generated layout tests can either abort immediately or stream per-check progress.

## Important APIs/data structures
Important macros/constants: `DEBUG_INIT`, `DEBUG_FPUTS`, `DEBUG_DOT`, `DEBUG_NL`, `DEBUG_FAIL`, `DEBUG_CHECK`, `DEBUG_FINI`, `CINT`, `CDBL`.

## Control flow
This file is primarily declarative. Control flow is pushed into the corresponding implementation files or generated tests that include this header.

## Dependencies
System headers: `<stdio.h>`, `<complex.h>`. Key macros: `DEBUG_INIT`, `DEBUG_FPUTS`, `DEBUG_DOT`, `DEBUG_NL`, `DEBUG_FAIL`, `DEBUG_CHECK`, `DEBUG_FINI`.

## Integration points
The file feeds the GNU Objective-C encoding regression suite, either as a generator input, a runtime helper, or a common support header for generated tests.

## Risks
Key risks are most failures terminate immediately, which makes latent diagnostic differences easy to miss until runtime.

## Test/build signals
As a header, it is validated indirectly by the tests that include it.

# Research: sources/gcc/gcc/testsuite/gcc.dg/attr-alloc_size-2.c

## Purpose
This tiny compile-only regression test checks that applying `alloc_size(1)` to a function with no parameters no longer crashes GCC. It comes from PR 36021.

## Important APIs/Data Structures
- `One declaration `char *foo() __attribute__((alloc_size(1)))`.`
- `No body or caller; the test is purely about robustness during parsing/validation.`

## Control Flow
The entire testcase is a single declaration. Compilation success itself is the expected signal.

## Dependencies
This testcase relies primarily on the default GCC testsuite harness plus the language mode and target support encoded in its `dg-*` directives.

## Integration Points
It targets front-end validation of `alloc_size` argument positions when the referenced parameter does not exist. The opening source comment frames the testcase as: PR c/36021 - __attribute__((alloc_size(n))) with function of no arguments causes gcc to segfault { dg-do compile }.

## Risks
This kind of one-line testcase exists because earlier code crashed instead of issuing a clean diagnostic. It remains a useful robustness guard.

## Test/Build Signals
The primary harness mode is `dg-do compile `.

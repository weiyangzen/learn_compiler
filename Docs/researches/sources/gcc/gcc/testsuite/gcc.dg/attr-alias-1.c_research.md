# Research: sources/gcc/gcc/testsuite/gcc.dg/attr-alias-1.c

## Purpose
This small regression test checks that GCC diagnoses a local alias declaration as ignored instead of trying to honor it. It comes from an old C++ bug report but is written as a C testcase.

## Important APIs/Data Structures
- `A local `extern void bar () __attribute__((__alias__("BAR")))` declaration inside `foo`.`
- `One `dg-warning` that the alias attribute is ignored in this context.`

## Control Flow
`foo` declares `bar` as an alias within block scope and then calls it. The test never runs meaningful code; it passes only if the compiler emits the expected warning about ignoring the attribute.

## Dependencies
Target/runtime gating comes from `dg-require-alias "" `.

## Integration Points
It targets declaration-context validation for the `alias` attribute. The opening source comment frames the testcase as: PR c++/12795.

## Risks
Alias attributes are sensitive to scope and linkage rules. If GCC becomes too permissive or crashes while handling block-scope aliases, this file will catch it.

## Test/Build Signals
The primary harness mode is `dg-do not found`. Diagnostic matching is part of the pass condition via 1 expected warning annotation(s).

# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/slp-42.c

## Purpose
Acts as a compile-only straight-line program vectorization test regression. The source is meant to drive GCC into a specific vectorizer transformation or dump message without needing to run a binary. It exercises one or more straight-line statement groups inside a counted loop and checks the expected SLP dump markers.

## Important APIs/Data Structures
- Named functions in the file are `foo`
- Key file-scope state includes `/* { dg-do compile } */ /* { dg-require-effective-target vect_int } */ int p[4096], q[4096];`.

## Control Flow
- The file contains 1 explicit loop construct(s). A common pattern is setup, one or more target loops that expose SLP candidates, and a final scalar verification loop guarded by `#pragma GCC novector` in executable tests.

## Dependencies
- Target gating depends on `dg-require-effective-target vect_int`

## Integration Points
- Its main testsuite contract is with GCC vectorizer dumps: the `dg-final` directives check loop counts, SLP pack formation, permutation nodes, or lane-load/store markers after compilation.

## Risks
- The file already records expected-failure cases in its directives, which signals deliberate variation across targets, vector lengths, or alignment models and makes exact dump strings fragile.
- Vector-length-sensitive sizing or predicates make this testcase brittle across fixed-length and variable-length back ends; a valid optimization change can alter the observed loop or pack counts.

## Test/Build Signals
- Mode is defined by `dg-do compile`.
- Primary success signals come from `dg-final` dump checks such as `dg-final { scan-tree-dump "vectorizing stmts using SLP" "vect" { xfail { vect_variable_length && { ! vect_strided8 } } } }`; `dg-final { scan-tree-dump "vectorized 1 loops" "vect" }`

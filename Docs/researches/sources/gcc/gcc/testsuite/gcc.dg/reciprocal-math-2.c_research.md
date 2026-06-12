# Research: sources/gcc/gcc/testsuite/gcc.dg/reciprocal-math-2.c

## Purpose
This file is a GCC testsuite C testcase for `reciprocal-math-2.c`. It is exercised through DejaGnu as a `compile` testcase and keeps its expected behavior close to the source via directives or assertions. The stated source-level intent is: Test __RECIPROCAL_MATH__ is not defined with -fno-reciprocal-math.. It pins down pragma parsing or pragma-driven semantics, so warnings, side effects, or layout changes must stay consistent across front-end refactors. Scenario-shaping options include -fno-reciprocal-math.

## Important APIs/data structures
- Pragmas or target directives exercised directly: #pragma GCC optimize "-freciprocal-math", #pragma GCC optimize "-fno-reciprocal-math".

## Control flow
There is little callable surface; the file mainly triggers parser, diagnostics, or dump checks through declarations and directives. Statement-level control flow is intentionally shallow.

## Dependencies
Compiler-pass dependencies are selected with options such as -fno-reciprocal-math. The file is otherwise self-contained and depends mainly on GCC plus DejaGnu directive processing.

## Integration points
`dg-do` contributes compile. `dg-options` contributes -fno-reciprocal-math. The path `sources/gcc/gcc/testsuite/gcc.dg/reciprocal-math-2.c` is integrated through the standard `gcc.dg` DejaGnu harness.

## Risks
Pragma parsing and scope handling are central, so subtle diagnostic-stack or state-restoration changes can surface here first. The main risk is narrow regression drift in the exact historical behavior the testcase was written to pin down.

## Test/build signals
Build/test signal summary: 17 source lines, 448 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), pragma coverage.

# Research: sources/gcc/gcc/testsuite/gcc.dg/void-cast-1.c

## Purpose
This compile-only warning test verifies that GCC does not warn for comma-expression left operands that are explicitly cast to `void`. It is a regression for bug 21159.

## Important APIs/data structures
- Globals `a`, `b`, `c`, and `d` are simple integer operands.
- Functions `e`, `f`, and `g` each return a comma expression whose discarded subexpressions are cast to `void`.
- `-Wall` enables the relevant warnings.

## Control flow
- There is no runtime path.
- The only behavior under test is diagnostic emission during compilation of the three return statements.

## Dependencies
- Depends on the C front end's warning logic for comma expressions.

## Integration points
- Protects warning-quality behavior rather than code generation.
- Complements `void-cast-2.c`, which covers the cases that should still warn.

## Risks
- Purely diagnostic: it cannot reveal runtime or optimization issues.
- The test is narrow to comma-expression warnings.

## Test/build signals
- `dg-do compile`.
- `dg-options "-Wall"`.
- Pass condition is absence of warnings for these forms.

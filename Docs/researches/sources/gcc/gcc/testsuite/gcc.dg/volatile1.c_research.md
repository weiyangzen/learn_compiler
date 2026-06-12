# Research: sources/gcc/gcc/testsuite/gcc.dg/volatile1.c

## Purpose
This regression file for PR c/12553 ensures GCC does not incorrectly mark the address-of expression for a volatile object as having side effects in a way that would confuse tree-SSA.

## Important APIs/data structures
- `f()` declares ordinary `int x;` and `volatile int y;`.
- The only statement is `&x == &y;`.
- There is no result use, no runtime check, and no explicit `dg-final`.

## Control flow
- No meaningful runtime flow; the important event is successful compilation of the comparison expression.

## Dependencies
- Depends on front-end and middle-end handling of `volatile` in address expressions.

## Integration points
- Protects SSA construction and side-effect marking around volatile lvalues whose address is taken but not dereferenced.

## Risks
- Minimal reproduction only; it catches the specific regression shape rather than broader volatile semantics.

## Test/build signals
- Compile-only regression with success defined by absence of compiler errors or internal inconsistencies.

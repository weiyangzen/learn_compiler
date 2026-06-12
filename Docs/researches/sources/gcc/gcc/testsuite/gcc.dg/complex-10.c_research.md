# Research: sources/gcc/gcc/testsuite/gcc.dg/complex-10.c

## Purpose
This file is a GCC testsuite directive-driven GCC regression case for `complex-10.c`. Its primary harness contract is compile under DejaGnu. The visible executable or macro entry surface centers on foo1, __real, foo2, __imag.

## Important APIs/data structures
- Function-like entry points or invoked helpers: foo1, __real, foo2, __imag.
- Struct types: C.
- File-scope objects or declarative anchors: i, p.

## Control flow
Interesting behavior is reached through foo1, __real, foo2, __imag. Visible control constructs include 2 `return`.

## Dependencies
The file is largely self-contained and depends mainly on the GCC front end plus DejaGnu harness processing.

## Integration points
`dg-do` contributes compile. The path `sources/gcc/gcc/testsuite/gcc.dg/complex-10.c` is integrated through standard `gcc.dg` directive-driven compilation or execution.

## Risks
The main risk is narrow regression drift: small parser, optimizer, or harness changes can invalidate the historical expectation.

## Test/build signals
Build/test signal summary: 16 source lines, 206 bytes, 1 `dg-do` markers, 1 `dg-options` markers, directive-driven gcc.dg coverage.

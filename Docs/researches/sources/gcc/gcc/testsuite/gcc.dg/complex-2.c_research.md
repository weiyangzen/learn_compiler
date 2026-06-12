# Research: sources/gcc/gcc/testsuite/gcc.dg/complex-2.c

## Purpose
This file is a GCC testsuite directive-driven GCC regression case for `complex-2.c`. Its primary harness contract is compile under DejaGnu. Inline options further shape the scenario with -std=iso9899:1990 -pedantic-errors.

## Important APIs/data structures
- The file keeps its API surface intentionally minimal and relies mostly on inline directives and spelling-sensitive source constructs.

## Control flow
Control flow is shallow and the testcase mainly triggers compiler behavior through declarations, expressions, or directives. There is little statement-level flow beyond one-shot setup or direct validation.

## Dependencies
Direct includes: "complex-2.h".

## Integration points
`dg-do` contributes compile. `dg-options` contributes -std=iso9899:1990 -pedantic-errors. The path `sources/gcc/gcc/testsuite/gcc.dg/complex-2.c` is integrated through standard `gcc.dg` directive-driven compilation or execution.

## Risks
The main risk is narrow regression drift: small parser, optimizer, or harness changes can invalidate the historical expectation.

## Test/build signals
Build/test signal summary: 7 source lines, 250 bytes, 1 `dg-do` markers, 1 `dg-options` markers, directive-driven gcc.dg coverage.

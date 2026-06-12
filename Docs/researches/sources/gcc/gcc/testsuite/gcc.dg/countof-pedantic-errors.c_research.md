# Research: sources/gcc/gcc/testsuite/gcc.dg/countof-pedantic-errors.c

## Purpose
This file is a GCC testsuite directive-driven GCC regression case for `countof-pedantic-errors.c`. Its primary harness contract is compile under DejaGnu. The visible executable or macro entry surface centers on countof, _Countof. Inline options further shape the scenario with -std=c23 -pedantic-errors.

## Important APIs/data structures
- Function-like entry points or invoked helpers: countof, _Countof.
- File-scope objects or declarative anchors: a.

## Control flow
Interesting behavior is reached through countof, _Countof. There is little statement-level flow beyond one-shot setup or direct validation.

## Dependencies
Direct includes: <stdcountof.h>.

## Integration points
`dg-do` contributes compile. `dg-options` contributes -std=c23 -pedantic-errors. `dg-error` contributes ISO C does not support. The path `sources/gcc/gcc/testsuite/gcc.dg/countof-pedantic-errors.c` is integrated through standard `gcc.dg` directive-driven compilation or execution.

## Risks
Expected diagnostics are part of the contract, so wording or location shifts can require testcase maintenance.

## Test/build signals
Build/test signal summary: 8 source lines, 193 bytes, 1 `dg-do` markers, 1 `dg-options` markers, 1 `dg-error` markers, directive-driven gcc.dg coverage.

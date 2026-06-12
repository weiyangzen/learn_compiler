# Research: sources/gcc/gcc/testsuite/gcc.dg/conv-2.c

## Purpose
This file is a GCC testsuite directive-driven GCC regression case for `conv-2.c`. Its primary harness contract is compile under DejaGnu. The visible executable or macro entry surface centers on f1, f2, main. Inline options further shape the scenario with -Wpointer-sign.

## Important APIs/data structures
- Function-like entry points or invoked helpers: f1, f2, main.
- File-scope objects or declarative anchors: lp, ulp, cp, ucp, scp.

## Control flow
Interesting behavior is reached through f1, f2, main. There is little statement-level flow beyond one-shot setup or direct validation.

## Dependencies
The file is largely self-contained and depends mainly on the GCC front end plus DejaGnu harness processing.

## Integration points
`dg-do` contributes compile. `dg-options` contributes -Wpointer-sign. `dg-warning` contributes pointer targets in assignment from 'long int \\*' to 'long unsigned int \\*' differ in signedness, pointer targets in assignment from 'long unsigned int \\*' to 'long int \\*' differ in signedness, differ in signedness, pointer targets in assignment from 'unsigned char \\*' to 'char \\*' differ in signedness, pointer targets in assignment from 'signed char \\*' to 'char \\*' differ in signedness, pointer targets in assignment from 'signed char \\*' to 'unsigned char \\*' differ in signedness, and 3 more. `dg-message` contributes note: expected '\[^\n'\]*' but argument is of type '\[^\n'\]*'" "note: expected. The path `sources/gcc/gcc/testsuite/gcc.dg/conv-2.c` is integrated through standard `gcc.dg` directive-driven compilation or execution.

## Risks
Expected diagnostics are part of the contract, so wording or location shifts can require testcase maintenance.

## Test/build signals
Build/test signal summary: 26 source lines, 1565 bytes, 1 `dg-do` markers, 1 `dg-options` markers, 10 `dg-warning` markers, 2 `dg-message` markers, directive-driven gcc.dg coverage.

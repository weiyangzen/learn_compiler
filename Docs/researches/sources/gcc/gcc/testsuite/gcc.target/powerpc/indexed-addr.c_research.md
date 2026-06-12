# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/indexed-addr.c

## Purpose
This compile test validates operand ordering for indexed addresses. The generated assembly must place the base register in `rA` and the index register in `rB`.

## Important APIs/Data Structures
`DejaGnu scan-assembler directives`, `do_one`

## Control Flow
The test is organized as small one-purpose entry points (`do_one`). Each function builds one vector or scalar pattern, returns it or stores it, and leaves overall validation to the DejaGnu assembler scans attached at the end of the file.

## Dependencies
Build options: `/* { dg-options "-O2" } */`.

## Integration Points
DejaGnu `scan-assembler` or dump checks are the final integration hook: the test only passes when the emitted assembly or RTL dump still matches the encoded backend expectation.

## Risks
Assembler regexes are brittle when instruction mnemonics, scheduling notes, or aliases change.

## Test/Build Signals
Mode: `/* { dg-do compile { target { powerpc*-*-* } } } */`. Post-build checks: `/* { dg-final { scan-assembler "3,\.*3,\.*4" } }`.

# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/leaf.c

## Purpose
This is a tiny prologue/epilogue test for leaf functions. It ensures a simple leaf routine does not allocate a stack frame unnecessarily.

## Important APIs/Data Structures
`DejaGnu scan-assembler directives`, `Leaf`

## Control Flow
The test is organized as small one-purpose entry points (`Leaf`). Each function builds one vector or scalar pattern, returns it or stores it, and leaves overall validation to the DejaGnu assembler scans attached at the end of the file.

## Dependencies
Build options: `/* { dg-options "-O2" } */`.

## Integration Points
DejaGnu `scan-assembler` or dump checks are the final integration hook: the test only passes when the emitted assembly or RTL dump still matches the encoded backend expectation.

## Risks
Assembler regexes are brittle when instruction mnemonics, scheduling notes, or aliases change.

## Test/Build Signals
Mode: `/* { dg-do compile { target rs6000-*-* } }  */`. Post-build checks: `/* { dg-final { scan-assembler-not "\tstwu 1,-\[0-9\]*(1)\n" } } */`.

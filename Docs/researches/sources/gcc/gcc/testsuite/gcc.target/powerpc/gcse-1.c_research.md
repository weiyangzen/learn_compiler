# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/gcse-1.c

## Purpose
This is a code-quality regression for GCSE and address handling. It checks that the backend does not redundantly materialize the high part of an array address in a simple scanning loop.

## Important APIs/Data Structures
`DejaGnu scan-assembler directives`

## Control Flow
The source contains 2 explicit loop construct(s), so behavior depends on repeated test or scan iterations rather than a single expression.

## Dependencies
Build options: `/* { dg-options "-O2" } */`.

## Integration Points
DejaGnu `scan-assembler` or dump checks are the final integration hook: the test only passes when the emitted assembly or RTL dump still matches the encoded backend expectation.

## Risks
Assembler regexes are brittle when instruction mnemonics, scheduling notes, or aliases change.

## Test/Build Signals
Mode: `/* { dg-do compile { target { *-*-linux* && ilp32 } } } */`. Post-build checks: `/* { dg-final { scan-assembler-times "@ha" 1 { target { ! fpic } } } } */`.

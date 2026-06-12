# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/lhs-2.c

## Purpose
This file exercises load-hit-store scheduling hazards. It checks that GCC inserts the right group-separating nop sequence for the selected processor scheduling model.

## Important APIs/Data Structures
`DejaGnu scan-assembler directives`, `f`

## Control Flow
The test is organized as small one-purpose entry points (`f`). Each function builds one vector or scalar pattern, returns it or stores it, and leaves overall validation to the DejaGnu assembler scans attached at the end of the file.

## Dependencies
Build options: `/* { dg-options "-O2 -mdejagnu-cpu=power6 -msched-groups" } */`.

## Integration Points
DejaGnu `scan-assembler` or dump checks are the final integration hook: the test only passes when the emitted assembly or RTL dump still matches the encoded backend expectation.

## Risks
Assembler regexes are brittle when instruction mnemonics, scheduling notes, or aliases change. CPU-specific expectations can fail when newer processors intentionally choose different but equivalent instructions.

## Test/Build Signals
Mode: `/* { dg-do compile { target { powerpc*-*-* } } } */`. Post-build checks: `/* { dg-final { scan-assembler "ori 1,1,0" } } */`.

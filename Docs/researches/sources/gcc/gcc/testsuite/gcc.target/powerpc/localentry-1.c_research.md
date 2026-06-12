# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/localentry-1.c

## Purpose
This file verifies `.localentry` emission under ELFv2. The backend must tag eligible functions correctly based on CPU and PC-relative mode settings.

## Important APIs/Data Structures
`DejaGnu scan-assembler directives`, `x`

## Control Flow
The test is organized as small one-purpose entry points (`x`). Each function builds one vector or scalar pattern, returns it or stores it, and leaves overall validation to the DejaGnu assembler scans attached at the end of the file.

## Dependencies
Target gates: `/* { dg-require-effective-target powerpc_elfv2 } */`; `/* { dg-require-effective-target power10_ok } */`. Build options: `/* { dg-options "-mdejagnu-cpu=power10 -O2" } */`.

## Integration Points
DejaGnu `scan-assembler` or dump checks are the final integration hook: the test only passes when the emitted assembly or RTL dump still matches the encoded backend expectation.

## Risks
Assembler regexes are brittle when instruction mnemonics, scheduling notes, or aliases change. CPU-specific expectations can fail when newer processors intentionally choose different but equivalent instructions.

## Test/Build Signals
Mode: `/* { dg-do compile } */`. Post-build checks: `/* { dg-final { scan-assembler {\.localentry\t\mx,1\M} } } */`; `/* { dg-final { scan-assembler {\.localentry\t\mz,1\M} } } */`.

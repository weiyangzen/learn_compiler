# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/gnuattr3.c

## Purpose
This file checks that PowerPC ELF `.gnu_attribute` metadata tracks the long-double ABI and hardware code path that GCC selected, even when no helper library call is required.

## Important APIs/Data Structures
`__builtin_copysignl`, `DejaGnu scan-assembler directives`, `cs`

## Control Flow
The test is organized as small one-purpose entry points (`cs`). Each function builds one vector or scalar pattern, returns it or stores it, and leaves overall validation to the DejaGnu assembler scans attached at the end of the file.

## Dependencies
Target gates: `/* { dg-require-effective-target powerpc_vsx } */`. Build options: `/* { dg-options "-O2 -mvsx -mabi=ibmlongdouble -Wno-psabi" } */`.

## Integration Points
DejaGnu `scan-assembler` or dump checks are the final integration hook: the test only passes when the emitted assembly or RTL dump still matches the encoded backend expectation.

## Risks
Assembler regexes are brittle when instruction mnemonics, scheduling notes, or aliases change.

## Test/Build Signals
Mode: `/* { dg-do compile { target { powerpc*-linux-* } } } */`. Post-build checks: `/* { dg-final { scan-assembler "gnu_attribute 4, 5" } } */`.

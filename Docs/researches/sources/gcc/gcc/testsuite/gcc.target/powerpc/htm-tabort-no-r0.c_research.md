# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/htm-tabort-no-r0.c

## Purpose
This file validates PowerPC hardware transactional memory support, either by compiling HTM builtins/intrinsics to the expected instructions or by running a small behavioral check against HTM status encodings.

## Important APIs/Data Structures
`__builtin_tabort`, `DejaGnu scan-assembler directives`, `abort`, `foo`

## Control Flow
The test is organized as small one-purpose entry points (`foo`). Each function builds one vector or scalar pattern, returns it or stores it, and leaves overall validation to the DejaGnu assembler scans attached at the end of the file.

## Dependencies
Target gates: `/* { dg-require-effective-target powerpc_htm_ok } */`. Build options: `/* { dg-options "-O2 -mhtm -ffixed-r3 -ffixed-r4 -ffixed-r5 -ffixed-r6 -ffixed-r7 -ffixed-r8 -ffixed-r9 -ffixed-r10 -ffixed-r11 -ffixed-r12" } */`.

## Integration Points
DejaGnu `scan-assembler` or dump checks are the final integration hook: the test only passes when the emitted assembly or RTL dump still matches the encoded backend expectation.

## Risks
Assembler regexes are brittle when instruction mnemonics, scheduling notes, or aliases change.

## Test/Build Signals
Mode: `/* { dg-do compile { target { powerpc*-*-* } } } */`. Post-build checks: `/* { dg-final { scan-assembler-not "tabort\\.\[ \t\]0" } } */`.

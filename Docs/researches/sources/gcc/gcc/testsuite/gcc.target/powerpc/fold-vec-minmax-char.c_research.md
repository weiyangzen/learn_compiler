# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/fold-vec-minmax-char.c

## Purpose
This file is a focused compile-time fold test for `minmax-char`. It verifies that `vec_max`, `vec_min` lower to the expected PowerPC Altivec/VSX instructions for the element types exercised in the source.

## Important APIs/Data Structures
`vec_max`, `vec_min`, `DejaGnu scan-assembler directives`, `vector signed char`, `vector unsigned char`, `vector bool char`, `test3_min`, `test6_min`, `test1_min`, `test2_min`

## Control Flow
The test is organized as small one-purpose entry points (`test3_min`, `test6_min`, `test1_min`, `test2_min`, `test4_min`, `test1_max`, `test2_max`). Each function builds one vector or scalar pattern, returns it or stores it, and leaves overall validation to the DejaGnu assembler scans attached at the end of the file.

## Dependencies
Headers: `#include <altivec.h>`. Target gates: `/* { dg-require-effective-target powerpc_altivec } */`. Build options: `/* { dg-options "-maltivec" } */`.

## Integration Points
The main integration boundary is GCC's PowerPC vector builtin overloading in `altivec.h`, which must map the source-level call to the backend internal builtin and then to the right instruction. DejaGnu `scan-assembler` or dump checks are the final integration hook: the test only passes when the emitted assembly or RTL dump still matches the encoded backend expectation.

## Risks
Assembler regexes are brittle when instruction mnemonics, scheduling notes, or aliases change.

## Test/Build Signals
Mode: `/* { dg-do compile } */`. Post-build checks: `/* { dg-final { scan-assembler-times "vminsb" 2 } } */`; `/* { dg-final { scan-assembler-times "vmaxsb" 1 } } */`; `/* { dg-final { scan-assembler-times "vminub" 3 } } */`; `/* { dg-final { scan-assembler-times "vmaxub" 1 } } */`.

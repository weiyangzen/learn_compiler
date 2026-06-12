# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/fold-vec-splat-8.c

## Purpose
This file is a focused compile-time fold test for `splat-8`. It verifies that `vec_splat`, `vec_splat_s8`, `vec_splat_u8` lower to the expected PowerPC Altivec/VSX instructions for the element types exercised in the source.

## Important APIs/Data Structures
`vec_splat`, `vec_splat_s8`, `vec_splat_u8`, `DejaGnu scan-assembler directives`, `vector signed char`, `vector unsigned char`, `testsc_1`, `testsc_2`, `testsc_3`, `testuc_1`

## Control Flow
The test is organized as small one-purpose entry points (`testsc_1`, `testsc_2`, `testsc_3`, `testuc_1`, `testuc_2`, `testuc_3`). Each function builds one vector or scalar pattern, returns it or stores it, and leaves overall validation to the DejaGnu assembler scans attached at the end of the file.

## Dependencies
Headers: `#include <altivec.h>`. Target gates: `/* { dg-require-effective-target powerpc_altivec } */`. Build options: `/* { dg-options "-maltivec -O2" } */`.

## Integration Points
The main integration boundary is GCC's PowerPC vector builtin overloading in `altivec.h`, which must map the source-level call to the backend internal builtin and then to the right instruction. DejaGnu `scan-assembler` or dump checks are the final integration hook: the test only passes when the emitted assembly or RTL dump still matches the encoded backend expectation.

## Risks
Assembler regexes are brittle when instruction mnemonics, scheduling notes, or aliases change.

## Test/Build Signals
Mode: `/* { dg-do compile } */`. Post-build checks: `/* { dg-final { scan-assembler-times "xxspltib|vspltisb" 6 } } */`.

# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/fold-vec-mergehl-char.c

## Purpose
This file is a focused compile-time fold test for `mergehl-char`. It verifies that `vec_merge`, `vec_mergeh`, `vec_mergel` lower to the expected PowerPC Altivec/VSX instructions for the element types exercised in the source.

## Important APIs/Data Structures
`vec_merge`, `vec_mergeh`, `vec_mergel`, `DejaGnu scan-assembler directives`, `vector signed char`, `vector bool char`, `vector unsigned char`, `testbc_l`, `testsc_l`, `testuc_l`

## Control Flow
The test is organized as small one-purpose entry points (`testbc_l`, `testsc_l`, `testuc_l`, `testbc_h`, `testsc_h`, `testuc_h`). Each function builds one vector or scalar pattern, returns it or stores it, and leaves overall validation to the DejaGnu assembler scans attached at the end of the file.

## Dependencies
Headers: `#include <altivec.h>`. Target gates: `/* { dg-require-effective-target powerpc_altivec } */`. Build options: `/* { dg-options "-maltivec -O2" } */`.

## Integration Points
The main integration boundary is GCC's PowerPC vector builtin overloading in `altivec.h`, which must map the source-level call to the backend internal builtin and then to the right instruction. DejaGnu `scan-assembler` or dump checks are the final integration hook: the test only passes when the emitted assembly or RTL dump still matches the encoded backend expectation.

## Risks
Assembler regexes are brittle when instruction mnemonics, scheduling notes, or aliases change.

## Test/Build Signals
Mode: `/* { dg-do compile } */`. Post-build checks: `/* { dg-final { scan-assembler-times "vmrghb" 3 } } */`; `/* { dg-final { scan-assembler-times "vmrglb" 3 } } */`.

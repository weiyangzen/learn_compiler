# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/fold-vec-shift-short.c

## Purpose
This file is a focused compile-time fold test for `shift-short`. It verifies that `vec_rl`, `vec_sl`, `vec_sr`, `vec_sra` lower to the expected PowerPC Altivec/VSX instructions for the element types exercised in the source.

## Important APIs/Data Structures
`vec_rl`, `vec_sl`, `vec_sr`, `vec_sra`, `DejaGnu scan-assembler directives`, `vector signed short`, `vector unsigned short`, `testsl_signed`, `testsl_unsigned`, `testsr_signed`

## Control Flow
The test is organized as small one-purpose entry points (`testsl_signed`, `testsl_unsigned`, `testsr_signed`, `testsr_unsigned`, `testsra_signed`, `testsra_unsigned`, `testrl_signed`, `testrl_unsigned`). Each function builds one vector or scalar pattern, returns it or stores it, and leaves overall validation to the DejaGnu assembler scans attached at the end of the file.

## Dependencies
Headers: `#include <altivec.h>`. Target gates: `/* { dg-require-effective-target powerpc_altivec } */`. Build options: `/* { dg-options "-maltivec -O2" } */`.

## Integration Points
The main integration boundary is GCC's PowerPC vector builtin overloading in `altivec.h`, which must map the source-level call to the backend internal builtin and then to the right instruction. DejaGnu `scan-assembler` or dump checks are the final integration hook: the test only passes when the emitted assembly or RTL dump still matches the encoded backend expectation.

## Risks
Assembler regexes are brittle when instruction mnemonics, scheduling notes, or aliases change.

## Test/Build Signals
Mode: `/* { dg-do compile } */`. Post-build checks: `/* { dg-final { scan-assembler-times "vslh" 2 } } */`; `/* { dg-final { scan-assembler-times "vsrh" 2 } } */`; `/* { dg-final { scan-assembler-times "vsrah" 2 } } */`; `/* { dg-final { scan-assembler-times "vrlh" 2 } } */`.

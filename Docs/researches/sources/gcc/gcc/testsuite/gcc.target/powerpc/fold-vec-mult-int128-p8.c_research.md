# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/fold-vec-mult-int128-p8.c

## Purpose
This file is a focused compile-time fold test for `mult-int128-p8`. It verifies that `vec_mul` lower to the expected PowerPC Altivec/VSX instructions for the element types exercised in the source.

## Important APIs/Data Structures
`vec_mul`, `DejaGnu scan-assembler directives`, `vector signed __int128`, `vector unsigned __int128`, `test1`, `test2`

## Control Flow
The test is organized as small one-purpose entry points (`test1`, `test2`). Each function builds one vector or scalar pattern, returns it or stores it, and leaves overall validation to the DejaGnu assembler scans attached at the end of the file.

## Dependencies
Headers: `#include "altivec.h"`. Target gates: `/* { dg-require-effective-target powerpc_vsx } */`; `/* { dg-require-effective-target int128 } */`; `/* { dg-require-effective-target lp64 } */`. Build options: `/* { dg-options "-mdejagnu-cpu=power8 -mvsx -O2" } */`; `/* { dg-additional-options "-maix64" { target powerpc-ibm-aix* } } */`.

## Integration Points
The main integration boundary is GCC's PowerPC vector builtin overloading in `altivec.h`, which must map the source-level call to the backend internal builtin and then to the right instruction. DejaGnu `scan-assembler` or dump checks are the final integration hook: the test only passes when the emitted assembly or RTL dump still matches the encoded backend expectation.

## Risks
Assembler regexes are brittle when instruction mnemonics, scheduling notes, or aliases change. CPU-specific expectations can fail when newer processors intentionally choose different but equivalent instructions.

## Test/Build Signals
Mode: `/* { dg-do compile } */`. Post-build checks: `/* { dg-final { scan-assembler-times {\mmulld\M} 6 } } */`; `/* { dg-final { scan-assembler-times {\mmulhdu\M} 2 } } */`.

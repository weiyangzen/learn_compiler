# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/fold-vec-splats-floatdouble.c

## Purpose
This file is a focused compile-time fold test for `splats-floatdouble`. It verifies that `vec_splat`, `vec_splats` lower to the expected PowerPC Altivec/VSX instructions for the element types exercised in the source.

## Important APIs/Data Structures
`vec_splat`, `vec_splats`, `DejaGnu scan-assembler directives`, `vector float`, `vector double`, `test1f`, `test1d`

## Control Flow
The test is organized as small one-purpose entry points (`test1f`, `test1d`). Each function builds one vector or scalar pattern, returns it or stores it, and leaves overall validation to the DejaGnu assembler scans attached at the end of the file.

## Dependencies
Headers: `#include <altivec.h>`. Target gates: `/* { dg-require-effective-target powerpc_vsx } */`. Build options: `/* { dg-options "-mvsx -O1" } */`.

## Integration Points
The main integration boundary is GCC's PowerPC vector builtin overloading in `altivec.h`, which must map the source-level call to the backend internal builtin and then to the right instruction. DejaGnu `scan-assembler` or dump checks are the final integration hook: the test only passes when the emitted assembly or RTL dump still matches the encoded backend expectation.

## Risks
Assembler regexes are brittle when instruction mnemonics, scheduling notes, or aliases change.

## Test/Build Signals
Mode: `/* { dg-do compile } */`. Post-build checks: `/* { dg-final { scan-assembler-times "xxpermdi" 1 } } */`; `/* { dg-final { scan-assembler-times {\mxscvdpspn?\M} 1 } } */`; `/* { dg-final { scan-assembler-times {\mvspltw\M|\mxxspltw\M} 1 } } */`.

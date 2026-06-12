# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/fold-vec-neg-int.p8.c

## Purpose
This file is a focused compile-time fold test for `neg-int.p8`. It verifies that `vec_neg` lower to the expected PowerPC Altivec/VSX instructions for the element types exercised in the source.

## Important APIs/Data Structures
`vec_neg`, `DejaGnu scan-assembler directives`, `vector signed int`, `test1`

## Control Flow
The test is organized as small one-purpose entry points (`test1`). Each function builds one vector or scalar pattern, returns it or stores it, and leaves overall validation to the DejaGnu assembler scans attached at the end of the file.

## Dependencies
Headers: `#include <altivec.h>`. Target gates: `/* { dg-require-effective-target powerpc_vsx } */`. Build options: `/* { dg-options "-O2 -mdejagnu-cpu=power8 -mvsx" } */`.

## Integration Points
The main integration boundary is GCC's PowerPC vector builtin overloading in `altivec.h`, which must map the source-level call to the backend internal builtin and then to the right instruction. DejaGnu `scan-assembler` or dump checks are the final integration hook: the test only passes when the emitted assembly or RTL dump still matches the encoded backend expectation.

## Risks
Assembler regexes are brittle when instruction mnemonics, scheduling notes, or aliases change. CPU-specific expectations can fail when newer processors intentionally choose different but equivalent instructions.

## Test/Build Signals
Mode: `/* { dg-do compile } */`. Post-build checks: `/* { dg-final { scan-assembler-times "xxspltib|vspltisw|vxor" 1 } } */`; `/* { dg-final { scan-assembler-times "vsubuwm" 1 } } */`; `/* { dg-final { scan-assembler-times "vmaxsw" 0 } } */`.

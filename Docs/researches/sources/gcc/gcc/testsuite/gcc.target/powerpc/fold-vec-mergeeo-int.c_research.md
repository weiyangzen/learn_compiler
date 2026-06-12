# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/fold-vec-mergeeo-int.c

## Purpose
This file is a focused compile-time fold test for `mergeeo-int`. It verifies that `vec_mergee`, `vec_mergeo` lower to the expected PowerPC Altivec/VSX instructions for the element types exercised in the source.

## Important APIs/Data Structures
`vec_mergee`, `vec_mergeo`, `DejaGnu scan-assembler directives`, `vector bool int`, `vector signed int`, `vector unsigned int`, `testbi_ee`, `testsi_ee`, `testui_ee`, `testbi_eo`

## Control Flow
The test is organized as small one-purpose entry points (`testbi_ee`, `testsi_ee`, `testui_ee`, `testbi_eo`, `testsi_eo`, `testui_eo`). Each function builds one vector or scalar pattern, returns it or stores it, and leaves overall validation to the DejaGnu assembler scans attached at the end of the file.

## Dependencies
Headers: `#include <altivec.h>`. Target gates: `/* { dg-require-effective-target powerpc_vsx } */`. Build options: `/* { dg-options "-mdejagnu-cpu=power8 -mvsx" } */`.

## Integration Points
The main integration boundary is GCC's PowerPC vector builtin overloading in `altivec.h`, which must map the source-level call to the backend internal builtin and then to the right instruction. DejaGnu `scan-assembler` or dump checks are the final integration hook: the test only passes when the emitted assembly or RTL dump still matches the encoded backend expectation.

## Risks
Assembler regexes are brittle when instruction mnemonics, scheduling notes, or aliases change. CPU-specific expectations can fail when newer processors intentionally choose different but equivalent instructions.

## Test/Build Signals
Mode: `/* { dg-do compile } */`. Post-build checks: `/* { dg-final { scan-assembler-times "vmrgew" 3 } } */`; `/* { dg-final { scan-assembler-times "vmrgow" 3 } } */`.

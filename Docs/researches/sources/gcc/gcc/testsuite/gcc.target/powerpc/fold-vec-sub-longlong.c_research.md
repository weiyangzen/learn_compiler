# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/fold-vec-sub-longlong.c

## Purpose
This file is a focused compile-time fold test for `sub-longlong`. It verifies that `vec_sub` lower to the expected PowerPC Altivec/VSX instructions for the element types exercised in the source.

## Important APIs/Data Structures
`vec_sub`, `DejaGnu scan-assembler directives`, `vector signed long long`, `vector bool long long`, `vector unsigned long long`, `test1`, `test2`, `test3`, `test4`, `test5`

## Control Flow
The test is organized as small one-purpose entry points (`test1`, `test2`, `test3`, `test4`, `test5`, `test6`). Each function builds one vector or scalar pattern, returns it or stores it, and leaves overall validation to the DejaGnu assembler scans attached at the end of the file.

## Dependencies
Headers: `#include <altivec.h>`. Target gates: `/* { dg-require-effective-target powerpc_vsx } */`. Build options: `/* { dg-options "-maltivec -mvsx" } */`; `/* { dg-additional-options "-mdejagnu-cpu=power8" { target { ! has_arch_pwr8 } } } */`.

## Integration Points
The main integration boundary is GCC's PowerPC vector builtin overloading in `altivec.h`, which must map the source-level call to the backend internal builtin and then to the right instruction. DejaGnu `scan-assembler` or dump checks are the final integration hook: the test only passes when the emitted assembly or RTL dump still matches the encoded backend expectation.

## Risks
Assembler regexes are brittle when instruction mnemonics, scheduling notes, or aliases change. CPU-specific expectations can fail when newer processors intentionally choose different but equivalent instructions.

## Test/Build Signals
Mode: `/* { dg-do compile } */`. Post-build checks: `/* { dg-final { scan-assembler-times "vsubudm" 6 } } */`.

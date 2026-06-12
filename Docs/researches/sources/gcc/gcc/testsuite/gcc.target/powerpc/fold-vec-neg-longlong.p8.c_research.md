# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/fold-vec-neg-longlong.p8.c

## Purpose
This file is a focused compile-time fold test for `neg-longlong.p8`. It verifies that `vec_neg` lower to the expected PowerPC Altivec/VSX instructions for the element types exercised in the source.

## Important APIs/Data Structures
`vec_neg`, `DejaGnu scan-assembler directives`

## Control Flow
The file is intentionally linear: it defines a tiny code pattern and relies on the testsuite harness to judge success from compile/assemble/run status plus post-build scans.

## Dependencies
Headers: `#include "fold-vec-neg-longlong.h"`. Target gates: `/* { dg-require-effective-target powerpc_vsx } */`. Build options: `/* { dg-options "-mdejagnu-cpu=power8 -mvsx -O2" } */`.

## Integration Points
The main integration boundary is GCC's PowerPC vector builtin overloading in `altivec.h`, which must map the source-level call to the backend internal builtin and then to the right instruction. DejaGnu `scan-assembler` or dump checks are the final integration hook: the test only passes when the emitted assembly or RTL dump still matches the encoded backend expectation.

## Risks
Assembler regexes are brittle when instruction mnemonics, scheduling notes, or aliases change. CPU-specific expectations can fail when newer processors intentionally choose different but equivalent instructions.

## Test/Build Signals
Mode: `/* { dg-do compile } */`. Post-build checks: `/* { dg-final { scan-assembler-times "xxspltib|vspltisw" 1 } } */`; `/* { dg-final { scan-assembler-times "vsubudm" 1 } } */`; `/* { dg-final { scan-assembler-times "vmaxsd" 0 } } */`.

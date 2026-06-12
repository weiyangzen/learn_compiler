# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/fold-vec-store-builtin_vec_xst-longlong.c

## Purpose
This file is a focused compile-time fold test for `store-builtin_vec_xst-longlong`. It verifies that `__builtin_vec_xst` lower to the expected PowerPC Altivec/VSX instructions for the element types exercised in the source.

## Important APIs/Data Structures
`__builtin_vec_xst`, `DejaGnu scan-assembler directives`, `vector signed long long`, `vector unsigned long long`

## Control Flow
The source is mostly macro-driven; `BUILD_VAR_TEST(TESTNAME1, VALUE, VAR_OFFSET, SAVETO)		\` and related definitions expand into the actual test functions. After preprocessing, GCC compiles a family of near-identical routines whose only differences are type, offset, or constant arguments.

## Dependencies
Headers: `#include <altivec.h>`. Target gates: `/* { dg-require-effective-target powerpc_vsx } */`. Build options: `/* { dg-options "-mvsx -O2 -mdejagnu-cpu=power8" } */`.

## Integration Points
The main integration boundary is GCC's PowerPC vector builtin overloading in `altivec.h`, which must map the source-level call to the backend internal builtin and then to the right instruction. DejaGnu `scan-assembler` or dump checks are the final integration hook: the test only passes when the emitted assembly or RTL dump still matches the encoded backend expectation.

## Risks
Assembler regexes are brittle when instruction mnemonics, scheduling notes, or aliases change. CPU-specific expectations can fail when newer processors intentionally choose different but equivalent instructions.

## Test/Build Signals
Post-build checks: `/* { dg-final { scan-assembler-times {\mstxvd2x\M|\mstxvx\M|\mstvx\M|\mpstxv\M} 12 } } */`.

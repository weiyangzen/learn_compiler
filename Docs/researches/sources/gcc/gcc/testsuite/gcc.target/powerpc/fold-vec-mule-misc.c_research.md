# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/fold-vec-mule-misc.c

## Purpose
This file is a focused compile-time fold test for `mule-misc`. It verifies that `__attribute__`, `__builtin_abort`, `vec_vmuleub`, `vec_vmuleuh` lower to the expected PowerPC Altivec/VSX instructions for the element types exercised in the source.

## Important APIs/Data Structures
`__attribute__`, `__builtin_abort`, `vec_vmuleub`, `vec_vmuleuh`, `vec_vmuloub`, `vec_vmulouh`, `__attribute__ annotations`, `DejaGnu scan-assembler directives`, `abort`, `vector unsigned char`

## Control Flow
Key entry points are `test_eub_char`, `test_oub_char`, `test_euh_short`, `test_ouh_short`, `main`. It also contains 4 conditional branch site(s), which are usually the code patterns the backend is expected to optimize or fuse.

## Dependencies
Headers: `#include <altivec.h>`. Target gates: `/* { dg-require-effective-target vmx_hw } */`. Build options: `/* { dg-options "-maltivec -O2 -save-temps" } */`.

## Integration Points
The main integration boundary is GCC's PowerPC vector builtin overloading in `altivec.h`, which must map the source-level call to the backend internal builtin and then to the right instruction. DejaGnu `scan-assembler` or dump checks are the final integration hook: the test only passes when the emitted assembly or RTL dump still matches the encoded backend expectation. Runnable cases integrate with the execution harness as well, using `abort()` to turn any semantic mismatch into a hard test failure.

## Risks
Assembler regexes are brittle when instruction mnemonics, scheduling notes, or aliases change. Runnable cases mix semantic validation with hardware availability, so missing runtime support can mask backend intent. Tests that inspect verbose asm annotations depend on backend debug-print formatting in addition to instruction choice.

## Test/Build Signals
Mode: `/* { dg-do run } */`. Post-build checks: `/* { dg-final { scan-assembler-times "vmuleub" 1 } } */`; `/* { dg-final { scan-assembler-times "vmuloub" 1 } } */`; `/* { dg-final { scan-assembler-times "vmuleuh" 1 } } */`; `/* { dg-final { scan-assembler-times "vmulouh" 1 } } */`.

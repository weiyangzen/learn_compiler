# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/fusion-p10-2logical.c

## Purpose
This file stress-tests POWER10 fusion opportunities by generating many compare, logical, or store patterns and then matching the backend's `-dp` annotated assembly names. The objective is to catch missed or regressed fused-form selection.

## Important APIs/Data Structures
`DejaGnu scan-assembler directives`, `vector bool char`, `vector unsigned int`

## Control Flow
The source is mostly macro-driven; `AND(a,b) ((a)&(b))` and related definitions expand into the actual test functions. After preprocessing, GCC compiles a family of near-identical routines whose only differences are type, offset, or constant arguments.

## Dependencies
Headers: `#include <altivec.h>`, `#include <stdint.h>`. Build options: `/* { dg-options "-mdejagnu-cpu=power10 -O3 -dp" } */`.

## Integration Points
The main integration boundary is GCC's PowerPC vector builtin overloading in `altivec.h`, which must map the source-level call to the backend internal builtin and then to the right instruction. DejaGnu `scan-assembler` or dump checks are the final integration hook: the test only passes when the emitted assembly or RTL dump still matches the encoded backend expectation.

## Risks
Assembler regexes are brittle when instruction mnemonics, scheduling notes, or aliases change. CPU-specific expectations can fail when newer processors intentionally choose different but equivalent instructions. Tests that inspect verbose asm annotations depend on backend debug-print formatting in addition to instruction choice.

## Test/Build Signals
Mode: `/* { dg-do compile { target { powerpc*-*-* } } } */`. Post-build checks: `/* { dg-final { scan-assembler-times {\mfuse_and_and\M/}                           32 { target lp64 } } } */`; `/* { dg-final { scan-assembler-times {\mfuse_andc_and\M/}                          96 { target lp64 } } } */`; `/* { dg-final { scan-assembler-times {\mfuse_andc_or\M/}                           64 { target lp64 } } } */`; `/* { dg-final { scan-assembler-times {\mfuse_andc_orc\M/}                          64 { target lp64 } } } */`.

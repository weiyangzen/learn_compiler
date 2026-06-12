# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/fusion.c

## Purpose
This is a code-generation test for pre-POWER10 fusion opportunities. It builds simple load patterns that should be recognized as fused address/load sequences by the PowerPC scheduler and combiner.

## Important APIs/Data Structures
`DejaGnu scan-assembler directives`

## Control Flow
The source is mostly macro-driven; `LARGE 0x12345` and related definitions expand into the actual test functions. After preprocessing, GCC compiles a family of near-identical routines whose only differences are type, offset, or constant arguments.

## Dependencies
Target gates: `/* { dg-require-effective-target powerpc_vsx } */`. Build options: `/* { dg-options "-mdejagnu-cpu=power7 -mdejagnu-tune=power8 -O3 -dp" } */`.

## Integration Points
DejaGnu `scan-assembler` or dump checks are the final integration hook: the test only passes when the emitted assembly or RTL dump still matches the encoded backend expectation.

## Risks
Assembler regexes are brittle when instruction mnemonics, scheduling notes, or aliases change. CPU-specific expectations can fail when newer processors intentionally choose different but equivalent instructions. Tests that inspect verbose asm annotations depend on backend debug-print formatting in addition to instruction choice.

## Test/Build Signals
Mode: `/* { dg-do compile { target { powerpc*-*-* } } } */`. Post-build checks: `/* { dg-final { scan-assembler-times "fusion_gpr_load"    6 } } */`; `/* { dg-final { scan-assembler-times "lbz"                2 } } */`; `/* { dg-final { scan-assembler-times "extsb"              1 } } */`; `/* { dg-final { scan-assembler-times "lhz"                2 } } */`.

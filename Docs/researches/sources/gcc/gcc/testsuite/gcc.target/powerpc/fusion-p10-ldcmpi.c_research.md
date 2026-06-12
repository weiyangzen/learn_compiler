# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/fusion-p10-ldcmpi.c

## Purpose
This file stress-tests POWER10 fusion opportunities by generating many compare, logical, or store patterns and then matching the backend's `-dp` annotated assembly names. The objective is to catch missed or regressed fused-form selection.

## Important APIs/Data Structures
`DejaGnu scan-assembler directives`

## Control Flow
Macro expansion drives much of the coverage through `TEST(type) \`. It also contains 12 conditional branch site(s), which are usually the code patterns the backend is expected to optimize or fuse.

## Dependencies
Headers: `#include <stdint.h>`. Build options: `/* { dg-options "-mdejagnu-cpu=power10 -O3 -dp" } */`.

## Integration Points
DejaGnu `scan-assembler` or dump checks are the final integration hook: the test only passes when the emitted assembly or RTL dump still matches the encoded backend expectation.

## Risks
Assembler regexes are brittle when instruction mnemonics, scheduling notes, or aliases change. CPU-specific expectations can fail when newer processors intentionally choose different but equivalent instructions. Tests that inspect verbose asm annotations depend on backend debug-print formatting in addition to instruction choice.

## Test/Build Signals
Mode: `/* { dg-do compile { target { powerpc*-*-* } } } */`. Post-build checks: `/* { dg-final { scan-assembler-times "lbz_cmpldi_cr0_QI_clobber_CCUNS_zero"   4 { target lp64 } } } */`; `/* { dg-final { scan-assembler-times "ld_cmpdi_cr0_DI_DI_CC_none"            24 { target lp64 } } } */`; `/* { dg-final { scan-assembler-times "ld_cmpdi_cr0_DI_clobber_CC_none"        8 { target lp64 } } } */`; `/* { dg-final { scan-assembler-times "ld_cmpldi_cr0_DI_DI_CCUNS_none"         2 { target lp64 } } } */`.

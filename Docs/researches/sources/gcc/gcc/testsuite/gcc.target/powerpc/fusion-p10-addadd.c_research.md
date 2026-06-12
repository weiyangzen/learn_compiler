# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/fusion-p10-addadd.c

## Purpose
This file stress-tests POWER10 fusion opportunities by generating many compare, logical, or store patterns and then matching the backend's `-dp` annotated assembly names. The objective is to catch missed or regressed fused-form selection.

## Important APIs/Data Structures
`DejaGnu scan-assembler directives`, `addadd0`, `addadd1`, `addadd2`, `vaddadd`, `vaddadd1`, `vaddadd2`

## Control Flow
The test is organized as small one-purpose entry points (`addadd0`, `addadd1`, `addadd2`, `vaddadd`, `vaddadd1`, `vaddadd2`). Each function builds one vector or scalar pattern, returns it or stores it, and leaves overall validation to the DejaGnu assembler scans attached at the end of the file.

## Dependencies
Build options: `/* { dg-options "-mdejagnu-cpu=power10 -O3 -dp" } */`.

## Integration Points
DejaGnu `scan-assembler` or dump checks are the final integration hook: the test only passes when the emitted assembly or RTL dump still matches the encoded backend expectation.

## Risks
Assembler regexes are brittle when instruction mnemonics, scheduling notes, or aliases change. CPU-specific expectations can fail when newer processors intentionally choose different but equivalent instructions. Tests that inspect verbose asm annotations depend on backend debug-print formatting in addition to instruction choice.

## Test/Build Signals
Mode: `/* { dg-do compile } */`. Post-build checks: `/* { dg-final { scan-assembler-times {\mfuse_add_add\M/}                3 { target lp64 } } } */`; `/* { dg-final { scan-assembler-times {\mfuse_vaddudm_vaddudm\M/}        3 { target lp64 } } } */`; `/* { dg-final { scan-assembler-times {\mfuse_add_add\M/}                3 { target ilp32 } } } */`; `/* { dg-final { scan-assembler-times {\mfuse_vaddudm_vaddudm\M/}        0 { target ilp32 } } } */`.

# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/fp128_conversions.c

## Purpose
This is a POWER10 runtime and codegen validation for 128-bit floating-point conversions. It checks both numeric behavior and the presence of the dedicated integer<->FP128 conversion instructions.

## Important APIs/Data Structures
`DejaGnu scan-assembler directives`, `abort`, `__float128`, `__ibm128`, `conv_i_2_fp`, `conv_i_2_fpd`, `conv_ui_2_fpd`, `conv_i128_2_fp128`, `conv_ui128_2_fp128`, `conv_fp128_2_i128`

## Control Flow
The file defines a family of narrow conversion helpers, then `main` constructs scalar and 128-bit test values, converts them, and compares the resulting bit patterns or numeric values against hard-coded expectations. Failure paths call `abort()`, while `dg-final` checks verify that POWER10 conversion opcodes appeared exactly once where expected.

## Dependencies
Headers: `#include <stdio.h>`, `#include <math.h>`, `#include <fenv.h>`, `#include <stdlib.h>`, `#include <wchar.h>`. Target gates: `/* { dg-require-effective-target power10_hw } */`. Build options: `/* { dg-options "-mdejagnu-cpu=power10 -save-temps" } */`.

## Integration Points
DejaGnu `scan-assembler` or dump checks are the final integration hook: the test only passes when the emitted assembly or RTL dump still matches the encoded backend expectation. Runnable cases integrate with the execution harness as well, using `abort()` to turn any semantic mismatch into a hard test failure.

## Risks
Assembler regexes are brittle when instruction mnemonics, scheduling notes, or aliases change. CPU-specific expectations can fail when newer processors intentionally choose different but equivalent instructions. Runnable cases mix semantic validation with hardware availability, so missing runtime support can mask backend intent. Tests that inspect verbose asm annotations depend on backend debug-print formatting in addition to instruction choice.

## Test/Build Signals
Mode: `/* { dg-do run } */`. Post-build checks: `/* { dg-final { scan-assembler-times {\mxscvsqqp\M} 1 } } */`; `/* { dg-final { scan-assembler-times {\mxscvuqqp\M} 1 } } */`; `/* { dg-final { scan-assembler-times {\mxscvqpsqz\M} 1 } } */`; `/* { dg-final { scan-assembler-times {\mxscvqpuqz\M} 1 } } */`.

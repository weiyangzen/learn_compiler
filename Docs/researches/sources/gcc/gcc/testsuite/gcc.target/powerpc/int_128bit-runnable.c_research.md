# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/int_128bit-runnable.c

## Purpose
This is a large POWER10 runnable validation for vector and scalar 128-bit integer operations. It combines execution checks with assembly scans so the backend must both compute correct results and select the ISA 3.1 instructions.

## Important APIs/Data Structures
`__attribute__`, `vec_all_eq`, `vec_all_ge`, `vec_all_gt`, `vec_all_le`, `vec_all_lt`, `vec_all_ne`, `vec_any_eq`, `vec_any_ge`, `vec_any_gt`

## Control Flow
Execution is centralized in `main`, which walks through many scalar and vector 128-bit cases: sign extension, shifts, rotates, comparisons, multiplication, division, modulo, and decimal/binary conversions. Each step computes an expected result, compares it to the intrinsic or operator output, and aborts on mismatch; the surrounding DejaGnu scans separately confirm the backend emitted the ISA 3.1 opcodes.

## Dependencies
Headers: `#include <altivec.h>`, `#include <stdio.h>`, `#include <stdlib.h>`, `#include <math.h>`. Target gates: `/* { dg-require-effective-target power10_hw } */`. Build options: `/* { dg-options "-mdejagnu-cpu=power10 -save-temps" } */`.

## Integration Points
The main integration boundary is GCC's PowerPC vector builtin overloading in `altivec.h`, which must map the source-level call to the backend internal builtin and then to the right instruction. DejaGnu `scan-assembler` or dump checks are the final integration hook: the test only passes when the emitted assembly or RTL dump still matches the encoded backend expectation. Runnable cases integrate with the execution harness as well, using `abort()` to turn any semantic mismatch into a hard test failure.

## Risks
Assembler regexes are brittle when instruction mnemonics, scheduling notes, or aliases change. CPU-specific expectations can fail when newer processors intentionally choose different but equivalent instructions. Endianness-sensitive layouts make the test vulnerable to lane-order misunderstandings or backend endian fixes. Runnable cases mix semantic validation with hardware availability, so missing runtime support can mask backend intent.

## Test/Build Signals
Mode: `/* { dg-do run } */`. Post-build checks: `/* { dg-final { scan-assembler-times {\mvextsd2q\M} 4 } } */`; `/* { dg-final { scan-assembler-times {\mvslq\M} 2 } } */`; `/* { dg-final { scan-assembler-times {\mvsrq\M} 2 } } */`; `/* { dg-final { scan-assembler-times {\mvsraq\M} 2 } } */`.

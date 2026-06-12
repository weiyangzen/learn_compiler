# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/le-altivec-consts.c

## Purpose
This runnable Altivec constant-synthesis test verifies that little-endian targets can build common vector constants directly, without falling back to vector loads from memory.

## Important APIs/Data Structures
`__attribute__`, `__attribute__ annotations`, `DejaGnu scan-assembler directives`, `memcmp`, `abort`, `v16qi_vspltisb`, `v16qi_vspltisb_neg`, `v16qi_vspltisb_addself`, `v16qi_vspltisb_neg_addself`, `v16qi_vspltish`

## Control Flow
Helper `check_*` functions compare vector registers against aligned reference arrays using `memcmp`, while the many `v16qi_*`, `v8hi_*`, and `v4si_*` routines instantiate constant vectors through macros. `main` runs each helper in sequence, so the test simultaneously validates runtime values and the final assembler prohibition on `lvx` for little-endian synthesis.

## Dependencies
Target gates: `/* { dg-require-effective-target powerpc_altivec } */`. Build options: `/* { dg-options "-maltivec -mabi=altivec -O2 -save-temps" } */`.

## Integration Points
DejaGnu `scan-assembler` or dump checks are the final integration hook: the test only passes when the emitted assembly or RTL dump still matches the encoded backend expectation. Runnable cases integrate with the execution harness as well, using `abort()` to turn any semantic mismatch into a hard test failure.

## Risks
Assembler regexes are brittle when instruction mnemonics, scheduling notes, or aliases change. Endianness-sensitive layouts make the test vulnerable to lane-order misunderstandings or backend endian fixes. Runnable cases mix semantic validation with hardware availability, so missing runtime support can mask backend intent. Tests that inspect verbose asm annotations depend on backend debug-print formatting in addition to instruction choice.

## Test/Build Signals
Mode: `/* { dg-do run { target vmx_hw } } */`; `/* { dg-do compile { target { ! vmx_hw } } } */`. Post-build checks: `/* { dg-final { scan-assembler-not "lvx" { target { powerpc*le-*-* } } } } */`.

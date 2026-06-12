# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512f-valignd-1.c

## Purpose

This file is a compile-only AVX-512F code-generation test for `_mm512_alignr_epi32`, `_mm512_mask_alignr_epi32`, `_mm512_maskz_alignr_epi32`. Its primary contract is that the compiler lower the source pattern to the expected backend form, with scan directives looking for `valignd` or related encodings in the assembler output.

## Important APIs/Data Structures

- Visible intrinsic entry points: `_mm512_alignr_epi32`, `_mm512_mask_alignr_epi32`, `_mm512_maskz_alignr_epi32`.
- Key vector and mask types: `__m512i`, `__mmask16`.
- File-scope operands/results exposed to the test body: `z`, `m1`.
- Locally defined functions: `avx512f_test`.

## Control Flow

Defines 1 top-level function: `avx512f_test`.

## Dependencies

Includes `<immintrin.h>`. Compilation is forced with options `-O2 -mavx512f`.

## Integration Points

The file plugs into the GCC DejaGNU testsuite as a `compile` test. Backend expectations are expressed through 3 assembler occurrence scans. Visible globals such as `z`, `m1` act as stable operands/results so the optimizer cannot erase the intrinsic sequence entirely.

## Risks

Assembler regex checks are brittle: small mnemonic, operand-order, or comment-format changes can fail the test even when semantics stay correct.

## Test/Build Signals

`dg-do compile` drives the test mode. `dg-options` requests `-O2 -mavx512f`. Post-build positive validation looks for `valignd` in the generated assembler or dumps.

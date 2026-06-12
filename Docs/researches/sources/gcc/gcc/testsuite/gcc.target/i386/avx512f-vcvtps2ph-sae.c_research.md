# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512f-vcvtps2ph-sae.c

## Purpose

This file is a compile-only AVX-512F code-generation test for `_mm512_cvtps_ph`, `_mm512_maskz_cvtps_ph`, `_mm512_mask_cvtps_ph`. Its primary contract is that the compiler lower the source pattern to the expected backend form, with scan directives looking for `vcvtps2ph` or related encodings in the assembler output.

## Important APIs/Data Structures

- Visible intrinsic entry points: `_mm512_cvtps_ph`, `_mm512_maskz_cvtps_ph`, `_mm512_mask_cvtps_ph`.
- Key vector and mask types: `__m512`, `__m256i`.
- File-scope operands/results exposed to the test body: `x`, `y`.
- Locally defined functions: `avx512f_test`.

## Control Flow

Defines 1 top-level function: `avx512f_test`.

## Dependencies

Includes `<immintrin.h>`. Compilation is forced with options `-O2 -mavx512f`.

## Integration Points

The file plugs into the GCC DejaGNU testsuite as a `compile` test. Backend expectations are expressed through 3 assembler occurrence scans. Visible globals such as `x`, `y` act as stable operands/results so the optimizer cannot erase the intrinsic sequence entirely.

## Risks

Assembler regex checks are brittle: small mnemonic, operand-order, or comment-format changes can fail the test even when semantics stay correct.

## Test/Build Signals

`dg-do compile` drives the test mode. `dg-options` requests `-O2 -mavx512f`. Post-build positive validation looks for `vcvtps2ph` in the generated assembler or dumps.

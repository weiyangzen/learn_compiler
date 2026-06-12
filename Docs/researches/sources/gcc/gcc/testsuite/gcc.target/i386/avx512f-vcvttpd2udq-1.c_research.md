# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512f-vcvttpd2udq-1.c

## Purpose

This file is a compile-only AVX-512F code-generation test for `_mm512_cvttpd_epu32`, `_mm512_mask_cvttpd_epu32`, `_mm512_maskz_cvttpd_epu32`, `_mm512_cvtt_roundpd_epu32`, `_mm512_mask_cvtt_roundpd_epu32`, `_mm512_maskz_cvtt_roundpd_epu32`. Its primary contract is that the compiler lower the source pattern to the expected backend form, with scan directives looking for `vcvttpd2udq` or related encodings in the assembler output.

## Important APIs/Data Structures

- Visible intrinsic entry points: `_mm512_cvttpd_epu32`, `_mm512_mask_cvttpd_epu32`, `_mm512_maskz_cvttpd_epu32`, `_mm512_cvtt_roundpd_epu32`, `_mm512_mask_cvtt_roundpd_epu32`, `_mm512_maskz_cvtt_roundpd_epu32`.
- Key vector and mask types: `__m512d`, `__m256i`, `__mmask8`.
- File-scope operands/results exposed to the test body: `s`, `res`, `m`.
- Locally defined functions: `avx512f_test`.

## Control Flow

Defines 1 top-level function: `avx512f_test`.

## Dependencies

Includes `<immintrin.h>`. Compilation is forced with options `-mavx512f -O2`.

## Integration Points

The file plugs into the GCC DejaGNU testsuite as a `compile` test. Backend expectations are expressed through 5 assembler occurrence scans. Visible globals such as `s`, `res`, `m` act as stable operands/results so the optimizer cannot erase the intrinsic sequence entirely.

## Risks

Assembler regex checks are brittle: small mnemonic, operand-order, or comment-format changes can fail the test even when semantics stay correct. The rounding-mode variants depend on exact SAE/rounding encoding selection, which can regress if builtin lowering or constant folding changes.

## Test/Build Signals

`dg-do compile` drives the test mode. `dg-options` requests `-mavx512f -O2`. Post-build positive validation looks for `vcvttpd2udq` in the generated assembler or dumps.

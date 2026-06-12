# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512f-vcvtudq2ps-1.c

## Purpose

This file is a compile-only AVX-512F code-generation test for `_mm512_cvtepu32_ps`, `_mm512_mask_cvtepu32_ps`, `_mm512_maskz_cvtepu32_ps`, `_mm512_cvt_roundepu32_ps`, `_mm512_mask_cvt_roundepu32_ps`, `_mm512_maskz_cvt_roundepu32_ps`. Its primary contract is that the compiler lower the source pattern to the expected backend form, with scan directives looking for `vcvtudq2ps` or related encodings in the assembler output.

## Important APIs/Data Structures

- Visible intrinsic entry points: `_mm512_cvtepu32_ps`, `_mm512_mask_cvtepu32_ps`, `_mm512_maskz_cvtepu32_ps`, `_mm512_cvt_roundepu32_ps`, `_mm512_mask_cvt_roundepu32_ps`, `_mm512_maskz_cvt_roundepu32_ps`.
- Key vector and mask types: `__m512i`, `__m512`, `__mmask8`.
- File-scope operands/results exposed to the test body: `s`, `res`, `m`.
- Locally defined functions: `avx512f_test`.

## Control Flow

Defines 1 top-level function: `avx512f_test`.

## Dependencies

Includes `<immintrin.h>`. Compilation is forced with options `-mavx512f -O2`.

## Integration Points

The file plugs into the GCC DejaGNU testsuite as a `compile` test. Backend expectations are expressed through 6 assembler occurrence scans. Visible globals such as `s`, `res`, `m` act as stable operands/results so the optimizer cannot erase the intrinsic sequence entirely.

## Risks

Assembler regex checks are brittle: small mnemonic, operand-order, or comment-format changes can fail the test even when semantics stay correct. The rounding-mode variants depend on exact SAE/rounding encoding selection, which can regress if builtin lowering or constant folding changes.

## Test/Build Signals

`dg-do compile` drives the test mode. `dg-options` requests `-mavx512f -O2`. Post-build positive validation looks for `vcvtudq2ps` in the generated assembler or dumps.

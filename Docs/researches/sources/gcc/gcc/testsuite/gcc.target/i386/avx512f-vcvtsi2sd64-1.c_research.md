# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512f-vcvtsi2sd64-1.c

## Purpose

This file is a compile-only AVX-512F code-generation test for `_mm_cvt_roundi64_sd`, `_mm_cvti64_sd`. Its primary contract is that the compiler lower the source pattern to the expected backend form, with scan directives looking for `vcvtsi2sdq` or related encodings in the assembler output.

## Important APIs/Data Structures

- Visible intrinsic entry points: `_mm_cvt_roundi64_sd`, `_mm_cvti64_sd`.
- Key vector and mask types: `__m128d`.
- File-scope operands/results exposed to the test body: `x`, `n`.
- Locally defined functions: `avx512f_test`.

## Control Flow

Defines 1 top-level function: `avx512f_test`.

## Dependencies

Includes `<immintrin.h>`. Compilation is forced with options `-mavx512f -O2`.

## Integration Points

Backend expectations are expressed through 2 assembler occurrence scans. Visible globals such as `x`, `n` act as stable operands/results so the optimizer cannot erase the intrinsic sequence entirely.

## Risks

Assembler regex checks are brittle: small mnemonic, operand-order, or comment-format changes can fail the test even when semantics stay correct. The rounding-mode variants depend on exact SAE/rounding encoding selection, which can regress if builtin lowering or constant folding changes.

## Test/Build Signals

`dg-options` requests `-mavx512f -O2`. Post-build positive validation looks for `vcvtsi2sdq` in the generated assembler or dumps.

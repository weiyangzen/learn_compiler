# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512f-vextractf64x4-1.c

## Purpose

This file is a compile-only AVX-512F code-generation test for `_mm512_extractf64x4_pd`, `_mm512_maskz_extractf64x4_pd`, `_mm512_mask_extractf64x4_pd`. Its primary contract is that the compiler lower the source pattern to the expected backend form, with scan directives looking for `vextractf64x4` or related encodings in the assembler output.

## Important APIs/Data Structures

- Visible intrinsic entry points: `_mm512_extractf64x4_pd`, `_mm512_maskz_extractf64x4_pd`, `_mm512_mask_extractf64x4_pd`.
- Key vector and mask types: `__m512d`, `__m256d`.
- File-scope operands/results exposed to the test body: `x`, `y`.
- Locally defined functions: `avx512f_test`.

## Control Flow

Defines 1 top-level function: `avx512f_test`.

## Dependencies

Includes `<immintrin.h>`. Compilation is forced with options `-mavx512f -O2 -fno-fuse-ops-with-volatile-access`.

## Integration Points

The file plugs into the GCC DejaGNU testsuite as a `compile` test. Backend expectations are expressed through 3 assembler occurrence scans. Visible globals such as `x`, `y` act as stable operands/results so the optimizer cannot erase the intrinsic sequence entirely.

## Risks

Assembler regex checks are brittle: small mnemonic, operand-order, or comment-format changes can fail the test even when semantics stay correct.

## Test/Build Signals

`dg-do compile` drives the test mode. `dg-options` requests `-mavx512f -O2 -fno-fuse-ops-with-volatile-access`. Post-build positive validation looks for `vextractf64x4` in the generated assembler or dumps.

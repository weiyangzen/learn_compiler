# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512f-vbroadcastsd-1.c

## Purpose

This file is a compile-only AVX-512F code-generation test for `_mm512_broadcastsd_pd`, `_mm512_mask_broadcastsd_pd`, `_mm512_maskz_broadcastsd_pd`. Its primary contract is that the compiler lower the source pattern to the expected backend form, with scan directives looking for `vbroadcastsd` or related encodings in the assembler output.

## Important APIs/Data Structures

- Visible intrinsic entry points: `_mm512_broadcastsd_pd`, `_mm512_mask_broadcastsd_pd`, `_mm512_maskz_broadcastsd_pd`.
- Key vector and mask types: `__m512d`, `__m128d`, `__mmask8`.
- File-scope operands/results exposed to the test body: `x`, `y`, `m`.
- Locally defined functions: `avx512f_test`.

## Control Flow

Defines 1 top-level function: `avx512f_test`.

## Dependencies

Includes `<immintrin.h>`. Compilation is forced with options `-mavx512f -O2`.

## Integration Points

The file plugs into the GCC DejaGNU testsuite as a `compile` test. Backend expectations are expressed through 3 assembler occurrence scans. Visible globals such as `x`, `y`, `m` act as stable operands/results so the optimizer cannot erase the intrinsic sequence entirely.

## Risks

Assembler regex checks are brittle: small mnemonic, operand-order, or comment-format changes can fail the test even when semantics stay correct.

## Test/Build Signals

`dg-do compile` drives the test mode. `dg-options` requests `-mavx512f -O2`. Post-build positive validation looks for `vbroadcastsd` in the generated assembler or dumps.

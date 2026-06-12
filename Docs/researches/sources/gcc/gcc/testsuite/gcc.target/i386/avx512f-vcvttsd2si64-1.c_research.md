# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512f-vcvttsd2si64-1.c

## Purpose

This file is a compile-only AVX-512F code-generation test for `_mm_cvttsd_i64`, `_mm_cvtt_roundsd_i64`. Its primary contract is that the compiler lower the source pattern to the expected backend form, with scan directives looking for `vcvttsd2siq` or related encodings in the assembler output.

## Important APIs/Data Structures

- Visible intrinsic entry points: `_mm_cvttsd_i64`, `_mm_cvtt_roundsd_i64`.
- Key vector and mask types: `__m128d`.
- File-scope operands/results exposed to the test body: `x`, `y`.
- Locally defined functions: `avx512f_test`.

## Control Flow

Defines 1 top-level function: `avx512f_test`.

## Dependencies

Includes `<immintrin.h>`. Compilation is forced with options `-O2 -fno-fuse-ops-with-volatile-access -mavx512f`.

## Integration Points

Backend expectations are expressed through 2 assembler occurrence scans. Visible globals such as `x`, `y` act as stable operands/results so the optimizer cannot erase the intrinsic sequence entirely.

## Risks

Assembler regex checks are brittle: small mnemonic, operand-order, or comment-format changes can fail the test even when semantics stay correct. The rounding-mode variants depend on exact SAE/rounding encoding selection, which can regress if builtin lowering or constant folding changes.

## Test/Build Signals

`dg-options` requests `-O2 -fno-fuse-ops-with-volatile-access -mavx512f`. Post-build positive validation looks for `vcvttsd2siq` in the generated assembler or dumps.

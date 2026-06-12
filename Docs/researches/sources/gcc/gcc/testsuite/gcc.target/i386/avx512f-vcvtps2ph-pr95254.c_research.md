# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512f-vcvtps2ph-pr95254.c

## Purpose

This file is a compile-only AVX-512F code-generation test for `_mm512_maskz_cvtps_ph`. Its primary contract is that the compiler lower the source pattern to the expected backend form, with scan directives looking for `vcvtps2ph` or related encodings in the assembler output.

## Important APIs/Data Structures

- Visible intrinsic entry points: `_mm512_maskz_cvtps_ph`.
- Key vector and mask types: `__m256i`, `__m512`, `__mmask16`.
- File-scope operands/results exposed to the test body: `res`.
- Locally defined functions: `foo`.

## Control Flow

Defines 1 top-level function: `foo`.

## Dependencies

Compilation is forced with options `-O2 -mavx512f`.

## Integration Points

The file plugs into the GCC DejaGNU testsuite as a `compile` test. Backend expectations are expressed through 1 negative assembler scan. Visible globals such as `res` act as stable operands/results so the optimizer cannot erase the intrinsic sequence entirely.

## Risks

Assembler regex checks are brittle: small mnemonic, operand-order, or comment-format changes can fail the test even when semantics stay correct.

## Test/Build Signals

`dg-do compile` drives the test mode. `dg-options` requests `-O2 -mavx512f`. Negative validation ensures patterns such as `vcvtps2ph` do not appear in the generated assembler.

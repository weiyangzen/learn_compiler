# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512f-vect-perm-2.c

## Purpose

This file is a compile-only AVX-512F code-generation test for none visible in this file. Its primary contract is that the compiler lower the source pattern to the expected backend form, with scan directives looking for `vpermpd` or related encodings in the assembler output.

## Important APIs/Data Structures

- File-scope operands/results exposed to the test body: `d1`, `d2`.

## Control Flow

Contains 1 loop for lane setup, data traversal, or repeated validation.

## Dependencies

Compilation is forced with options `-O2 -ftree-vectorize -ffast-math -march=skylake-avx512 -mprefer-vector-width=512`.

## Integration Points

The file plugs into the GCC DejaGNU testsuite as a `compile` test. Backend expectations are expressed through 1 assembler occurrence scan. Visible globals such as `d1`, `d2` act as stable operands/results so the optimizer cannot erase the intrinsic sequence entirely.

## Risks

Assembler regex checks are brittle: small mnemonic, operand-order, or comment-format changes can fail the test even when semantics stay correct.

## Test/Build Signals

`dg-do compile` drives the test mode. `dg-options` requests `-O2 -ftree-vectorize -ffast-math -march=skylake-avx512 -mprefer-vector-width=512`. Post-build positive validation looks for `vpermpd` in the generated assembler or dumps.

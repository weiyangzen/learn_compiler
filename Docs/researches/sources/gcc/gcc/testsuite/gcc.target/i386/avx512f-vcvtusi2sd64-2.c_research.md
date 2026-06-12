# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512f-vcvtusi2sd64-2.c

## Purpose

This file is a compile-only AVX-512F code-generation test for `_mm_set_pd`, `_mm_cvtu64_sd`. Its primary contract is that the compiler lower the source pattern to the expected backend form, with scan directives looking for none visible in this file or related encodings in the assembler output.

## Important APIs/Data Structures

- Visible intrinsic entry points: `_mm_set_pd`, `_mm_cvtu64_sd`.
- Key vector and mask types: `union128d`.
- Locally defined functions: `compute_vcvtusi2sd`, `avx512f_test`.

## Control Flow

Defines 2 top-level functions: `compute_vcvtusi2sd`, `avx512f_test`. Conditional checks guard expected results and fall through to `abort`/`__builtin_abort` on mismatch (1 visible branch checks). Runtime value validation goes through the union-based helper checkers from the AVX-512F test harness.

## Dependencies

Includes `"avx512f-check.h"`. Compilation is forced with options `-mavx512f -O2`. The test only runs when effective-target checks such as `avx512f` pass.

## Integration Points

`avx512f-check.h` provides the harness entry point and common abort-on-failure conventions used by AVX-512 runtime tests.

## Risks

The main risk is silent loss of coverage if optimization rewrites the pattern into a different but semantically equivalent sequence than the regex or helper expects.

## Test/Build Signals

`dg-options` requests `-mavx512f -O2`. `dg-require-effective-target` gates execution on avx512f.

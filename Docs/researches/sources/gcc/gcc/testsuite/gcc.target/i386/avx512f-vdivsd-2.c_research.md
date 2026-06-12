# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512f-vdivsd-2.c

## Purpose

This file is a runtime AVX-512F regression test centered on `_mm_mask_div_sd`, `_mm_maskz_div_sd`, `_mm_div_round_sd`, `_mm_mask_div_round_sd`, `_mm_maskz_div_round_sd`. It executes the intrinsic sequence under optimized compilation and treats any mismatch as a hard failure, so the goal is to validate semantic behavior, lane placement, or bit-preserving casts rather than just emitted mnemonics.

## Important APIs/Data Structures

- Visible intrinsic entry points: `_mm_mask_div_sd`, `_mm_maskz_div_sd`, `_mm_div_round_sd`, `_mm_mask_div_round_sd`, `_mm_maskz_div_round_sd`.
- Key vector and mask types: `union128d`.
- Locally defined functions: `calc_div`, `avx512f_test`.

## Control Flow

Defines 2 top-level functions: `calc_div`, `avx512f_test`. Contains 2 loops for lane setup, data traversal, or repeated validation. Conditional checks guard expected results and fall through to `abort`/`__builtin_abort` on mismatch (5 visible branch checks). Runtime value validation goes through the union-based helper checkers from the AVX-512F test harness.

## Dependencies

Includes `"avx512f-check.h"`, `"avx512f-helper.h"`, `"avx512f-mask-type.h"`. Compilation is forced with options `-O2 -mavx512f`. The test only runs when effective-target checks such as `avx512f` pass.

## Integration Points

The file plugs into the GCC DejaGNU testsuite as a `run` test. `avx512f-check.h` provides the harness entry point and common abort-on-failure conventions used by AVX-512 runtime tests. Helper headers supply shared vector typedefs, mask aliases, or reusable expectation macros rather than redefining them locally.

## Risks

Runtime coverage is narrow and uses fixed constants, so it is good at catching regressions in lowering or lane order but not exhaustive across edge cases. The rounding-mode variants depend on exact SAE/rounding encoding selection, which can regress if builtin lowering or constant folding changes.

## Test/Build Signals

`dg-do run` drives the test mode. `dg-options` requests `-O2 -mavx512f`. `dg-require-effective-target` gates execution on avx512f. Execution success is encoded as the absence of `abort`/`__builtin_abort`.

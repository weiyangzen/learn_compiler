# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512f-vfixupimmsd-2.c

## Purpose
This is a run-time AVX-512 regression test for repairing scalar double exceptional values with fixupimm control tables. It computes expected results in scalar or lane-wise form, executes `_mm_fixupimm_sd`, `_mm_mask_fixupimm_sd`, `_mm_maskz_fixupimm_sd`, and aborts on any mismatch so the file doubles as both a semantic check and a mask-behavior check.

## Important APIs/Data Structures
- The test data is marshalled through concrete union wrappers `union128d`, `union128i_q`, `MASK_TYPE`/`MASK_VALUE` for AVX-512 writemasks so the same values can be addressed as vectors and per-lane arrays.
- Intrinsic entry points exercised in this file: `_mm_fixupimm_sd`, `_mm_mask_fixupimm_sd`, `_mm_maskz_fixupimm_sd`.
- Reference helpers such as `compute_fixupimmpd` build the expected scalar result before each comparison.

## Control Flow
- The test first builds a reference answer in software via `compute_fixupimmpd`, usually by iterating `SIZE` lanes or modelling scalar-lane behavior explicitly.
- It then invokes the unmasked form first and follows with masked, zero-masked, round-control, or mask3 variants when those entry points are present in the source.
- Reference buffers are rewritten with `MASK_MERGE` and `MASK_ZERO` before each masked comparison so the expected inactive-lane policy matches AVX-512 writemask semantics.
- Each result is validated with a union or vector checker, and any mismatch triggers `abort()`, which is the only in-file failure path.

## Dependencies
- Direct includes: `"avx512f-check.h"`, `"avx512f-helper.h"`, `"math_m_pi.h"`, `<float.h>`, `"avx512f-mask-type.h"`.
- Build options requested by the file: `-mavx512f -O2 -std=gnu99`.
- Feature/runtime gates declared in the file: `avx512f`, `c99_runtime`.

## Integration Points
- The source lives under `gcc.target/i386`, so it plugs into GCC's target-specific testsuite and is meant to run under the DejaGNU harness rather than as a standalone program.
- The file also integrates directly with GCC's Intel intrinsic front end through `<immintrin.h>` or equivalent helper headers, so successful lowering depends on builtin expansion and x86 backend pattern selection.

## Risks
- The run-time coverage is only as strong as the reference model in this file. If `CALC`/`compute_*` is wrong in the same way as the intrinsic expansion, the regression can slip through.
- This file touches NaN, infinity, sign, or max-finite edge cases, so it is sensitive to platform math-library behavior and to how the test encodes exceptional-value expectations.

## Test/Build Signals
- Test mode: `dg-do run`.
- Compiler options: `-mavx512f -O2 -std=gnu99`.
- Prerequisite effective targets: `avx512f`, `c99_runtime`.
- Primary success signal: all checker calls succeed and `abort()` never executes.

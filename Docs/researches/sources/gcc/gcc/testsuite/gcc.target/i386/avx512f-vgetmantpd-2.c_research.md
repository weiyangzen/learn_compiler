# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512f-vgetmantpd-2.c

## Purpose
This is a run-time AVX-512 regression test for normalizing mantissas in packed double lanes. It computes expected results in scalar or lane-wise form, executes `_getmant_pd`, `_mask_getmant_pd`, `_maskz_getmant_pd`, and aborts on any mismatch so the file doubles as both a semantic check and a mask-behavior check.

## Important APIs/Data Structures
- The test data is marshalled through the width-generic `UNION_TYPE (...)` storage macro, `MASK_TYPE`/`MASK_VALUE` for AVX-512 writemasks so the same values can be addressed as vectors and per-lane arrays.
- Width-generic intrinsic families are invoked through the helper macro as `_getmant_pd`, `_mask_getmant_pd`, `_maskz_getmant_pd`.
- Reference helpers such as `get_norm_mant`, `CALC` build the expected scalar result before each comparison.

## Control Flow
- The test first builds a reference answer in software via `get_norm_mant`, `CALC`, usually by iterating `SIZE` lanes or modelling scalar-lane behavior explicitly.
- It then invokes the unmasked form first and follows with masked, zero-masked, round-control, or mask3 variants when those entry points are present in the source.
- Reference buffers are rewritten with `MASK_MERGE` and `MASK_ZERO` before each masked comparison so the expected inactive-lane policy matches AVX-512 writemask semantics.
- Each result is validated with a union or vector checker, and any mismatch triggers `abort()`, which is the only in-file failure path.

## Dependencies
- Direct includes: `"avx512f-helper.h"`, `"avx512f-mask-type.h"`, `<math.h>`.
- Build options requested by the file: `-O2 -mavx512f -std=c99 -mfpmath=sse`.
- Feature/runtime gates declared in the file: `avx512f`, `c99_runtime`.
- The local `AVX512F` define selects width-generic helper behavior from the support headers included by the test.

## Integration Points
- The source lives under `gcc.target/i386`, so it plugs into GCC's target-specific testsuite and is meant to run under the DejaGNU harness rather than as a standalone program.
- Files using `INTRINSIC (...)`, `UNION_TYPE (...)`, or `MASK_TYPE` are parameterized by the local AVX-512 helper layer, which lets a single test template cover 128-, 256-, or 512-bit shapes depending on `AVX512F_LEN`.

## Risks
- The run-time coverage is only as strong as the reference model in this file. If `CALC`/`compute_*` is wrong in the same way as the intrinsic expansion, the regression can slip through.
- This file touches NaN, infinity, sign, or max-finite edge cases, so it is sensitive to platform math-library behavior and to how the test encodes exceptional-value expectations.

## Test/Build Signals
- Test mode: `dg-do run`.
- Compiler options: `-O2 -mavx512f -std=c99 -mfpmath=sse`.
- Prerequisite effective targets: `avx512f`, `c99_runtime`.
- Primary success signal: all checker calls succeed and `abort()` never executes.

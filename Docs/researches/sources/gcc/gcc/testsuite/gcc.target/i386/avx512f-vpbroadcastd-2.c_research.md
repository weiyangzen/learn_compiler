# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512f-vpbroadcastd-2.c

## Purpose
This is a run-time AVX-512 regression test for broadcasting a 32-bit integer across a vector. It computes expected results in scalar or lane-wise form, executes `_broadcastd_epi32`, `_mask_broadcastd_epi32`, `_maskz_broadcastd_epi32`, `_set1_epi32`, and 2 more, and aborts on any mismatch so the file doubles as both a semantic check and a mask-behavior check.

## Important APIs/Data Structures
- The test data is marshalled through the width-generic `UNION_TYPE (...)` storage macro, `MASK_TYPE`/`MASK_VALUE` for AVX-512 writemasks so the same values can be addressed as vectors and per-lane arrays.
- Width-generic intrinsic families are invoked through the helper macro as `_broadcastd_epi32`, `_mask_broadcastd_epi32`, `_maskz_broadcastd_epi32`, `_set1_epi32`, `_mask_set1_epi32`, `_maskz_set1_epi32`.
- Reference helpers such as `CALC` build the expected scalar result before each comparison.

## Control Flow
- The test first builds a reference answer in software via `CALC`, usually by iterating `SIZE` lanes or modelling scalar-lane behavior explicitly.
- It then invokes the unmasked form first and follows with masked, zero-masked, round-control, or mask3 variants when those entry points are present in the source.
- Reference buffers are rewritten with `MASK_MERGE` and `MASK_ZERO` before each masked comparison so the expected inactive-lane policy matches AVX-512 writemask semantics.
- Each result is validated with a union or vector checker, and any mismatch triggers `abort()`, which is the only in-file failure path.

## Dependencies
- Direct includes: `"avx512f-helper.h"`, `"avx512f-mask-type.h"`.
- Build options requested by the file: `-O2 -mavx512f`.
- Feature/runtime gates declared in the file: `avx512f`.
- The local `AVX512F` define selects width-generic helper behavior from the support headers included by the test.

## Integration Points
- The source lives under `gcc.target/i386`, so it plugs into GCC's target-specific testsuite and is meant to run under the DejaGNU harness rather than as a standalone program.
- Files using `INTRINSIC (...)`, `UNION_TYPE (...)`, or `MASK_TYPE` are parameterized by the local AVX-512 helper layer, which lets a single test template cover 128-, 256-, or 512-bit shapes depending on `AVX512F_LEN`.

## Risks
- The run-time coverage is only as strong as the reference model in this file. If `CALC`/`compute_*` is wrong in the same way as the intrinsic expansion, the regression can slip through.

## Test/Build Signals
- Test mode: `dg-do run`.
- Compiler options: `-O2 -mavx512f`.
- Prerequisite effective targets: `avx512f`.
- Primary success signal: all checker calls succeed and `abort()` never executes.

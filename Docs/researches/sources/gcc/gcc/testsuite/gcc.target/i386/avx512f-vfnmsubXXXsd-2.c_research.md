# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512f-vfnmsubXXXsd-2.c

## Purpose
This is a run-time AVX-512 regression test for negated fused multiply-subtract. It computes expected results in scalar or lane-wise form, executes `_mm_mask_fnmsub_sd`, `_mm_mask3_fnmsub_sd`, `_mm_maskz_fnmsub_sd`, `_mm_fnmsub_round_sd`, and 3 more, and aborts on any mismatch so the file doubles as both a semantic check and a mask-behavior check.

## Important APIs/Data Structures
- The test data is marshalled through concrete union wrappers `union128d`, `MASK_TYPE`/`MASK_VALUE` for AVX-512 writemasks so the same values can be addressed as vectors and per-lane arrays.
- Intrinsic entry points exercised in this file: `_mm_mask_fnmsub_sd`, `_mm_mask3_fnmsub_sd`, `_mm_maskz_fnmsub_sd`, `_mm_fnmsub_round_sd`, `_mm_mask_fnmsub_round_sd`, `_mm_mask3_fnmsub_round_sd`, `_mm_maskz_fnmsub_round_sd`.
- Reference helpers such as `calc_add`, `calc_add_3` build the expected scalar result before each comparison.

## Control Flow
- The test first builds a reference answer in software via `calc_add`, `calc_add_3`, usually by iterating `SIZE` lanes or modelling scalar-lane behavior explicitly.
- It then invokes the unmasked form first and follows with masked, zero-masked, round-control, or mask3 variants when those entry points are present in the source.
- Reference buffers are rewritten with `MASK_MERGE` and `MASK_ZERO` before each masked comparison so the expected inactive-lane policy matches AVX-512 writemask semantics.
- Each result is validated with a union or vector checker, and any mismatch triggers `abort()`, which is the only in-file failure path.

## Dependencies
- Direct includes: `"avx512f-check.h"`, `"avx512f-helper.h"`, `"avx512f-mask-type.h"`.
- Build options requested by the file: `-O2 -mavx512f`.
- Feature/runtime gates declared in the file: `avx512f`.

## Integration Points
- The source lives under `gcc.target/i386`, so it plugs into GCC's target-specific testsuite and is meant to run under the DejaGNU harness rather than as a standalone program.
- The file also integrates directly with GCC's Intel intrinsic front end through `<immintrin.h>` or equivalent helper headers, so successful lowering depends on builtin expansion and x86 backend pattern selection.

## Risks
- The run-time coverage is only as strong as the reference model in this file. If `CALC`/`compute_*` is wrong in the same way as the intrinsic expansion, the regression can slip through.
- Rounding-control tests here mostly validate that the rounded entry points execute and preserve lane-selection semantics; they do not exhaustively probe every IEEE corner case.

## Test/Build Signals
- Test mode: `dg-do run`.
- Compiler options: `-O2 -mavx512f`.
- Prerequisite effective targets: `avx512f`.
- Primary success signal: all checker calls succeed and `abort()` never executes.

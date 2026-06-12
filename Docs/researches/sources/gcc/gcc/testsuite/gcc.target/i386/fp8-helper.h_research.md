# Research: sources/gcc/gcc/testsuite/gcc.target/i386/fp8-helper.h

## Purpose
This header centralizes FP8 conversion and inspection helpers for x86 tests that need deterministic conversions between `_Float16`, compact 8-bit float encodings, and wider integer or FP views.

## Important APIs/data structures
Locally defined routines: `convert_fp16_to_hf8, convert_fp16_to_bf8, convert_fp16_to_fp8, convert_bf8_to_fp16, convert_hf8_to_fp16, convert_bf8_to_fp32, convert_hf8_to_fp32, convert_fp8_to_fp32, fp8_isNan, bf8_isInf, and 2 more`. Compiler builtins: `__builtin_isinf, __builtin_isnan`. Notable macros or defines: `FP8_HELPER_UNCLUDED`. Included support comes from `<stdint.h>, <inttypes.h>`. The main data carriers are `Float16Union`, `Floatuint32Union`, and the conversion helpers for BF8 and HF8 in both directions, plus NaN and Inf classifiers and integer-shift helpers on x86-64.

## Control flow
The file defines `convert_fp16_to_hf8, convert_fp16_to_bf8, convert_fp16_to_fp8, convert_bf8_to_fp16, convert_hf8_to_fp16, convert_bf8_to_fp32, convert_hf8_to_fp32, convert_fp8_to_fp32, fp8_isNan, bf8_isInf, and 2 more` as a minimal control-flow skeleton. Those routines exist only to make a backend choice visible enough for the DejaGnu scans.

## Dependencies
Source-level dependencies: `<stdint.h>, <inttypes.h>`. Compiler-provided operations under test: `__builtin_isinf, __builtin_isnan`.

## Integration points
The primary integration point is DejaGnu: directives select the target, compiler flags, and final pattern checks that connect this source file to GCC’s regression suite.

## Risks
The helpers implement several packed-format edge cases by hand, so rounding, denormal, and NaN or Inf handling are easy places for subtle regressions. The x86-64-only integer-shift helpers also create architecture-dependent behavior that consumers must account for.

## Test/build signals
The file relies on its surrounding test harness rather than local scan directives.

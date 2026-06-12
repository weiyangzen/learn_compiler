# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512fp16-helper.h

## Purpose
Shared runtime support for AVX512-FP16 execution tests. It emulates half-precision operations through wider float operations, initializes canonical inputs, and centralizes result comparison so individual runtime tests can focus on one intrinsic family.

## Important APIs/Data Structures
Defined or emphasized types include `zmm`. Primary x86 APIs are `_mm512_cvtph_ps`, `_mm512_extractf32x8_ps`, `_mm512_cvtps_ph`, `_mm512_insertf32x8`. Compiler builtins used include `__builtin_nanf`. Key macros shaping the test are `AVX512FP16_HELPER_INCLUDED`, `NOINLINE`, `_ROUND_NINT`, `_ROUND_CUR`, `AVX512F_MAX_ELEM`, `TO_STRING(x)`, `STRINGIFY(x)`, `NAME_OF(NAME)`. Entry points and helpers are `unpack_ph_2twops`, `pack_twops_2ph`, `display_ps`, `TO_STRING`, `check_results_mask`, `init_src`, `init_src_nanf`, `init_dest`. `V512` is the central data structure: a union that aliases the same 512-bit payload as FP16, FP32, FP64, integer, and vector register views so tests can pack, unpack, emulate, and compare lanes without separate buffers.

## Control Flow
The header sets up globals (`src1`, `src2`, `src3`, `src3f`, `n_errs`), packs float test patterns into half-precision vectors, optionally injects NaNs, and exposes comparators. Runtime tests typically call `init_src` or `init_src_nanf`, run one intrinsic path, then call `check_results` or `check_results_mask`; a mismatch increments `n_errs` and causes the including test to abort.

## Dependencies
Direct headers: `"avx512f-helper.h"`, `<string.h>`, `<math.h>`, `<limits.h>`, `<float.h>`.

## Integration Points
At the compiler boundary, the source integrates frontend intrinsic declarations with backend pattern matching: changing builtin signatures, mask conventions, or opcode selection rules would change this test’s outcome. This header is a shared integration point for many AVX512-FP16 runtime tests in the same directory; changes here can silently affect dozens of independent testcase outcomes.

## Risks
Because expected values are derived by converting through `float`, the helper intentionally tolerates a 1-bit half-precision ULP difference. That keeps tests practical but can hide edge cases if an intrinsic has behavior that diverges from the emulation model in more subtle ways. The shared globals also mean accidental state leakage between tests is possible if a runtime case skips initialization.

## Test/Build Signals
No notable details were extracted beyond the source skeleton.

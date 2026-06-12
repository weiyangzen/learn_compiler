# Research: sources/gcc/gcc/config/i386/avx10_2minmaxintrin.h

## Purpose

`avx10_2minmaxintrin.h` provides AVX10.2 min/max intrinsics with selectable comparison behavior across BF16, FP16, FP32, and FP64 data types. Instead of exposing only the classic fixed-behavior `min` and `max` operations, this header binds the newer instruction family where an immediate control selects the exact minimum/maximum semantics. It covers packed vector forms and scalar low-lane forms, plus explicit-rounding variants where the hardware interface requires a rounding control.

## Important APIs/Data Structures

The file works across `__m128bh`/`__m256bh`/`__m512bh`, `__m128h`/`__m256h`/`__m512h`, `__m128`/`__m256`/`__m512`, and `__m128d`/`__m256d`/`__m512d`. The important API groups are `_mm*_minmax_pbh`, `_mm*_minmax_ph`, `_mm*_minmax_ps`, and `_mm*_minmax_pd` for packed BF16, FP16, FP32, and FP64 data; `_mm*_minmax_sd`, `_mm*_minmax_sh`, and `_mm*_minmax_ss` for scalar low-lane operations; and `_mm512_*_round_*` plus scalar `_mm_*_round_sd`, `_mm_*_round_sh`, and `_mm_*_round_ss` families for explicit rounding control. Every family also has masked and zero-masked variants, and all of them take an immediate selector `__C` that chooses the min/max policy implemented by the backend instruction.

The header consistently uses zero vectors for zero-masked forms and uses undefined-value helpers for some full-width unmasked passthrough operands when the builtin signature requires a merge input even though an all-ones mask makes that operand irrelevant.

## Control Flow

The file uses the standard AVX10.2 header structure: reject direct inclusion, push a temporary `target("avx10.2")` if needed, define the wrappers, then pop the target options at the end. Unlike the arithmetic BF16 header, almost the entire public surface is conditional on `__OPTIMIZE__`. In optimized builds the file emits inline wrappers around `__builtin_ia32_minmax*` builtins. In non-optimized builds it replaces nearly every entry point with a macro so the immediate selector `__C` and rounding control `__R` remain visible to the builtin call and do not get hidden behind a non-inlined function boundary.

Packed 512-bit FP16, FP32, and FP64 forms default to `_MM_FROUND_CUR_DIRECTION` when the public API does not accept an explicit rounding argument. Scalar low-lane FP16, FP32, and FP64 forms follow the same pattern: default-round wrappers use current direction, and `_round_` variants accept an explicit rounding immediate.

## Dependencies

The header depends on `<immintrin.h>` for all x86 vector typedefs, mask typedefs, zero helpers, undefined-value helpers, and `_MM_FROUND_CUR_DIRECTION`. Backend behavior depends on GCC i386 builtins such as `__builtin_ia32_minmaxbf16*`, `__builtin_ia32_minmaxph*`, `__builtin_ia32_minmaxps*`, `__builtin_ia32_minmaxpd*`, `__builtin_ia32_minmaxsh_mask_round`, `__builtin_ia32_minmaxss_mask_round`, and `__builtin_ia32_minmaxsd_mask_round`.

## Integration Points

This header connects a single conceptual instruction family to many different public vector types and calling conventions. It is an integration layer between BF16, FP16, FP32, and FP64 APIs, between packed and scalar low-lane operations, and between default-rounding and explicit-rounding forms. The heavy use of macros in non-optimized builds also reflects integration with GCC’s immediate-handling rules: the public API is shaped so callers can use the same intrinsic names regardless of optimization mode while the backend still sees literal immediates.

## Risks

The biggest risk is that the control immediate `__C` is opaque at the callsite. The intrinsic names do not encode which min/max policy is selected, so correctness depends on passing the right immediate for NaN handling, sign rules, and ordering semantics. Scalar forms introduce another subtlety because only the low lane is semantically active while the remaining lanes come from merge or undefined operands dictated by the builtin interface. The `__OPTIMIZE__` split is also a risk surface: optimized and non-optimized builds expose the same API names through different mechanisms, so regressions can appear only in one configuration if a macro or inline definition drifts.

## Test/Build Signals

The most important build signals are compile-only coverage for both `__OPTIMIZE__` branches and explicit tests that exercise legal immediate values for `__C` and `__R`. Because the API spans many type domains, type-resolution tests should confirm that BF16, FP16, FP32, and FP64 forms pick the right builtin and mask width. Scalar-lane tests are especially useful because they validate both the low-lane result semantics and the chosen merge behavior for non-result lanes. As with the other headers, successful use also depends on inclusion through `<immintrin.h>` and availability of the AVX10.2 builtin set.

# Research: sources/gcc/gcc/config/i386/avx10_2bf16intrin.h

## Purpose

`avx10_2bf16intrin.h` exposes the AVX10.2 BF16 intrinsic surface that GCC wants users to reach through `<immintrin.h>`. The header is a thin ABI-facing shim over GCC i386 builtins for BF16 arithmetic, fused arithmetic, transcendental-style approximation helpers, exponent/mantissa transforms, comparisons, and classification. It spans 128-bit, 256-bit, and 512-bit BF16 vector widths, so its main job is to present consistent `_mm*`, `_mm256*`, and `_mm512*` entry points while delegating all real semantics to backend builtins.

## Important APIs/Data Structures

The core data types are `__m128bh`, `__m256bh`, and `__m512bh` for packed BF16 lanes, paired with `__mmask8`, `__mmask16`, and `__mmask32` for lane masks. The exported API families include basic arithmetic such as `_mm*_add_pbh`, `_mm*_sub_pbh`, `_mm*_mul_pbh`, `_mm*_div_pbh`, `_mm*_min_pbh`, `_mm*_max_pbh`, and `_mm*_scalef_pbh`; fused forms such as `_mm*_fmadd_pbh`, `_mm*_fmsub_pbh`, `_mm*_fnmadd_pbh`, and `_mm*_fnmsub_pbh` with normal, masked, zero-masked, and `mask3` variants; approximation and decomposition helpers such as `_mm*_rsqrt_pbh`, `_mm*_sqrt_pbh`, `_mm*_rcp_pbh`, `_mm*_getexp_pbh`, `_mm*_roundscale_pbh`, `_mm*_reduce_pbh`, and `_mm*_getmant_pbh`; and predicate-style APIs such as `_mm*_fpclass_pbh_mask`, `_mm*_cmp_pbh_mask`, and scalar compare helpers like `_mm_comieq_sbh`.

Immediate-controlled operations rely on integer parameters or enum-encoded flags. `getmant` combines `_MM_MANTISSA_NORM_ENUM` and `_MM_MANTISSA_SIGN_ENUM` into the immediate passed to the builtin. `roundscale`, `reduce`, `fpclass`, and `cmp` also expose immediate arguments that the backend instruction selection expects to stay compile-time friendly.

## Control Flow

The file starts by rejecting direct inclusion and insisting on `<immintrin.h>`. If `__AVX10_2__` is not already enabled, it temporarily pushes GCC target options, enables `target("avx10.2")`, and defines `__DISABLE_AVX10_2__` so it can restore the prior state at the end of the file.

Nearly every intrinsic is a straight inline wrapper around a matching `__builtin_ia32_*` entry point. Unmasked forms usually call the builtin with an all-ones mask, masked forms thread through a merge operand, zero-masked forms synthesize a zero vector with `_mm*_setzero_si*`, and classification/comparison helpers return mask scalars instead of vectors. Some immediate-sensitive families switch between inline definitions and macro definitions under `#ifdef __OPTIMIZE__`; that pattern is used so GCC can keep immediate arguments visible to the builtin even when inlining is not available.

The header ends by popping the target options if it had to enable AVX10.2 locally.

## Dependencies

The header depends on the x86 intrinsic type system provided by `<immintrin.h>`, including BF16 vector typedefs, mask typedefs, zero constructors, and enum constants used for mantissa control. Its executable behavior depends entirely on GCC i386 builtins such as `__builtin_ia32_addbf16*`, `__builtin_ia32_fmaddbf16*`, `__builtin_ia32_cmpbf16*`, and related mask-aware variants. It also depends on GCC accepting target pragmas and GNU inline semantics.

## Integration Points

This header is part of GCC’s public intrinsic layer for x86 userspace code. User code includes `<immintrin.h>`, calls these wrappers, and the frontend lowers them to the corresponding i386 builtins. From there, the x86 backend must recognize the builtin names, enforce the AVX10.2 feature requirement, and emit the correct instruction encodings. The macro versus inline split for some immediate-bearing APIs is also an integration point with GCC’s optimizer configuration, because the public API is intentionally shaped to preserve constant immediates across build modes.

## Risks

The main correctness risk is semantic mismatch between the public wrapper names and the underlying builtin contracts. Masked, zero-masked, and `mask3` forms do not share the same merge behavior, so callers can easily select the wrong flavor. Immediate-bearing APIs such as `cmp`, `fpclass`, `roundscale`, `reduce`, and `getmant` are also brittle because invalid or non-constant immediates can fail compilation or silently request different instruction behavior than intended. Another risk is portability: this header compiles only in a GCC environment that understands the AVX10.2 builtin set and BF16 vector types. Finally, because most APIs are pure wrappers, any backend bug in the corresponding builtin propagates directly through this public header with almost no validation at the header layer.

## Test/Build Signals

Useful signals are mostly compile-time. Successful use requires inclusion through `<immintrin.h>` and either an AVX10.2 compilation target or the local pragma fallback path. Both optimized and non-optimized builds matter because several families switch between inline and macro definitions under `__OPTIMIZE__`. The presence of many immediate-controlled entry points means compile-only tests that exercise legal and illegal immediate values are valuable. Build coverage should also confirm that 128-bit, 256-bit, and 512-bit variants all resolve to the expected builtin names and that masked and zero-masked forms preserve lane-count conventions through `__mmask8`, `__mmask16`, and `__mmask32`.

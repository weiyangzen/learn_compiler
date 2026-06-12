# Research: sources/gcc/gcc/config/i386/avx10_2mediaintrin.h

## Purpose

`avx10_2mediaintrin.h` exposes AVX10.2 media-style packed arithmetic intrinsics. The header groups together byte and word dot-product instructions that accumulate into 32-bit lanes, half-precision dot products that accumulate into single-precision floats, and masked MPSADBW helpers for sum-of-absolute-difference style matching. Its job is to present the public intrinsic API while binding each entry point to the corresponding GCC x86 builtin.

## Important APIs/Data Structures

The key integer result types are `__m128i`, `__m256i`, and `__m512i`, used by the byte and word dot-product families. The corresponding APIs cover signed and unsigned combinations: `_mm*_dpbssd_epi32`, `_mm*_dpbssds_epi32`, `_mm*_dpbsud_epi32`, `_mm*_dpbsuds_epi32`, `_mm*_dpbuud_epi32`, `_mm*_dpbuuds_epi32` for byte products, and `_mm*_dpwsud_epi32`, `_mm*_dpwsuds_epi32`, `_mm*_dpwusd_epi32`, `_mm*_dpwusds_epi32`, `_mm*_dpwuud_epi32`, `_mm*_dpwuuds_epi32` for word products. The floating accumulation family uses `__m128`, `__m256`, and `__m512` as results with `__m128h`, `__m256h`, and `__m512h` half inputs through `_mm*_dpph_ps`. The file also exports masked `_mm*_mpsadbw_epu8` forms for 128-bit, 256-bit, and 512-bit SAD pattern matching, with an immediate control operand selecting the sub-block pattern.

Masks follow destination lane counts: `__mmask8` for 128-bit and many 256-bit dot-product results, `__mmask16` for 512-bit 32-bit-lane results and 512-bit FP32 dot products, and `__mmask32` for 512-bit MPSADBW because its destination is packed 16-bit lanes.

## Control Flow

The file starts with the usual direct-include guard and optional temporary `target("avx10.2")` enablement. It then defines several unmasked 128-bit and 256-bit dot-product forms as macros that cast public vector types to backend vector aliases and call the builtin directly. Masked and zero-masked variants are implemented as inline wrappers around explicit mask or maskz builtins. The 512-bit dot-product and half-dot-product families are emitted as inline functions rather than simple macros.

`_mm*_dpph_ps` wrappers follow the same merge and zero-mask structure as the integer dot products but return FP32 vectors. The MPSADBW family is split by `__OPTIMIZE__`: optimized builds use inline wrappers, while non-optimized builds fall back to macros that preserve the immediate argument as a direct builtin operand.

As in sibling AVX10.2 headers, target options are popped at the end if the file enabled them locally.

## Dependencies

The header depends on `<immintrin.h>` for vector typedefs, mask typedefs, and zero constructors such as `_mm_setzero_si128`, `_mm256_setzero_si256`, and `_mm512_setzero_epi32`. Behavior depends on GCC i386 builtins such as `__builtin_ia32_vpdpbssd*`, `__builtin_ia32_vpdpwsud*`, `__builtin_ia32_vdpphps*`, and `__builtin_ia32_mpsadbw*`, including their mask and maskz forms.

## Integration Points

This file integrates directly with backend instruction selection for AVX10.2 media instructions. It also bridges multiple vector domains: integer accumulation for byte and word dot products, half-precision inputs combined with FP32 accumulation for `_dpph_ps`, and immediate-controlled byte comparison windows for `_mpsadbw_epu8`. The macro-based unmasked entry points show that part of the public API is deliberately kept very thin so the frontend emits builtins with minimal wrapper logic.

## Risks

The primary risk is signedness confusion. The header exports many similarly named families whose only distinction is whether each operand is interpreted as signed or unsigned and whether saturation is applied to the 32-bit accumulation result. Mask widths also vary by result shape rather than by raw register width, so it is easy to apply the wrong mask type when moving between 256-bit and 512-bit forms. Another risk is that the unmasked 128-bit and 256-bit dot products are macros, not functions, which makes argument evaluation and type coercion more sensitive to caller expressions even though the casts reduce most ambiguity. The MPSADBW family also relies on an immediate operand, so misuse of non-constant control values can fail at compile time.

## Test/Build Signals

Compile-time signals should cover AVX10.2 feature gating, successful lowering of each signedness/saturation family, and both `__OPTIMIZE__` branches for `_mpsadbw_epu8`. Type-shape checks are important because mask widths differ across the integer, half-dot-product, and MPSADBW families. Good build coverage should also confirm that macro-defined unmasked forms and inline-defined masked forms generate compatible types and that zero-masked variants use the correct zero constructor for the destination element width.

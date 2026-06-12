# Research: sources/gcc/gcc/config/i386/sm4intrin.h

## Purpose
This header exposes GCC intrinsics for the x86 SM4 block-cipher instructions across 128-bit, 256-bit, and 512-bit vector widths. It extends the normal x86 intrinsic surface with both key-schedule and round operations.

## Important APIs/Data Structures
The 128-bit and 256-bit APIs are `_mm_sm4key4_epi32`, `_mm256_sm4key4_epi32`, `_mm_sm4rnds4_epi32`, and `_mm256_sm4rnds4_epi32`. The 512-bit APIs are `_mm512_sm4key4_epi32` and `_mm512_sm4rnds4_epi32`. All wrappers use `__m128i`, `__m256i`, or `__m512i` and map directly to `__builtin_ia32_vsm4*` builtins.

## Control Flow
The file has two separate compile-time feature regions. One region enables `target("sm4")` for the 128-bit and 256-bit interfaces. A second region enables `target("sm4,avx10.2")` when either `__SM4__` or `__AVX10_2__` is missing, which gates the 512-bit forms.

## Dependencies
The header must be included through `<immintrin.h>`. It depends on GCC vector typedefs, SM4-specific backend builtins, and AVX10.2 support for the 512-bit forms.

## Integration Points
`sources/gcc/gcc/config/i386/immintrin.h` includes this file, so SM4 becomes available through GCC's umbrella intrinsic include path. The backend must support both the SM4 builtins and the `avx10.2` feature string for the widest forms.

## Risks
The split feature gating means 128/256-bit support and 512-bit support can diverge in surprising ways if a configuration has SM4 but not AVX10.2. There is also no runtime capability detection, so portable consumers still need external dispatch logic.

## Test/Build Signals
The file signals two distinct build surfaces: plain `sm4` and combined `sm4,avx10.2`. Good coverage should compile both sections, confirm that `<immintrin.h>` remains the only supported entry point, and verify that the backend exposes the 128/256/512 builtins consistently.

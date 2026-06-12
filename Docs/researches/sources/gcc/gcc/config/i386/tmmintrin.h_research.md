# Research: sources/gcc/gcc/config/i386/tmmintrin.h

## Purpose
This header provides GCC's SSSE3 intrinsic layer. It adds horizontal arithmetic, multiply-add, shuffle, sign, align, and absolute-value operations for both 128-bit SSE vectors and legacy `__m64` MMX-style vectors.

## Important APIs/Data Structures
Representative APIs include `_mm_hadd_epi16`, `_mm_hsub_epi32`, `_mm_maddubs_epi16`, `_mm_mulhrs_epi16`, `_mm_shuffle_epi8`, `_mm_sign_epi16`, `_mm_alignr_epi8`, and `_mm_abs_epi32`, along with corresponding `__m64` variants such as `_mm_hadd_pi16` and `_mm_abs_pi8`. The file depends on the standard x86 vector types and routes most work to `__builtin_ia32_*` SSSE3 builtins.

## Control Flow
The file includes `pmmintrin.h` first to pull in earlier SSE definitions, then conditionally enables `target("ssse3")`. Most wrappers are plain inline forwards. `_mm_alignr_epi8` and `_mm_alignr_pi8` are special because they multiply the immediate byte count by eight before passing it to the backend builtin, and they use inline-vs-macro split behavior under `__OPTIMIZE__`.

## Dependencies
Dependencies include `pmmintrin.h`, the `ssse3` target feature, GCC vector/MMX types, and the relevant `__builtin_ia32_*` builtins. The file sits in the standard SSE header stack and assumes those earlier headers have already established the basic types and operations.

## Integration Points
`sources/gcc/gcc/config/i386/smmintrin.h` includes this file, and `immintrin.h` reaches it through the normal umbrella include chain. It therefore serves as an intermediate layer between earlier SSE headers and later SSE4-family headers.

## Risks
The presence of both `__m128i` and legacy `__m64` APIs increases surface area and compatibility burden. The alignr immediate scaling is another risk point because the wrapper intentionally transforms the user operand before calling the builtin; mistakes there would silently alter generated code.

## Test/Build Signals
The inclusion of `pmmintrin.h`, the `ssse3` target push/pop, and the special-cased immediate wrappers are the main build signals. Coverage should include both vector widths and both optimized and non-optimized compilation for the alignr intrinsics.

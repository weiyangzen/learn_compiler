# Research: sources/gcc/gcc/config/i386/mm3dnow.h

## Purpose
This header exposes AMD 3DNow! and 3DNow!A intrinsics implemented on top of MMX vector types. It also re-exports write-prefetch support through `prfchwintrin.h`.

## Important APIs/Data Structures
Representative intrinsics include `_m_femms`, `_m_pavgusb`, `_m_pf2id`, `_m_pfacc`, `_m_pfadd`, `_m_pfcmpeq`, `_m_pfmax`, `_m_pfrcp`, `_m_pfrsqrt`, `_m_pfsub`, `_m_pi2fd`, `_m_prefetch`, `_m_from_float`, `_m_to_float`, plus the 3DNow!A-only `_m_pf2iw`, `_m_pfnacc`, `_m_pfpnacc`, `_m_pi2fw`, and `_m_pswapd`. The header reuses `__m64`, `__v2sf`, and related vector types defined by `mmintrin.h`.

## Control Flow
The file includes `mmintrin.h` and `prfchwintrin.h`, then conditionally enables `3dnow` and later `3dnowa` target scopes if those features are not already active. The public functions are all inline wrappers over builtins, with 64-bit mode requesting `sse` alongside 3DNow support to satisfy type/codegen prerequisites.

## Dependencies
It depends on MMX type definitions from `mmintrin.h`, on GCC x86 builtins for 3DNow instructions, and on `prfchwintrin.h` for `_m_prefetchw` compatibility. Feature macros `__3dNOW__`, `__3dNOW_A__`, and occasionally `__SSE__` steer the target pragmas.

## Integration Points
This header extends the x86 intrinsic family for legacy AMD SIMD code. It is pulled in directly by users or indirectly through broader intrinsic headers, and it relies on the MMX baseline established by `mmintrin.h`.

## Risks
3DNow is obsolete and uncommon, which makes regressions harder to catch. The split feature enablement between `3dnow` and `3dnowa`, plus the mixed MMX/SSE prerequisite logic on x86-64, is a specific maintenance risk.

## Test/Build Signals
Compile tests should verify inclusion order, target-pragma behavior, and compatibility with `__m64` types. Runtime tests are only meaningful on hardware or emulators that still support 3DNow instructions.

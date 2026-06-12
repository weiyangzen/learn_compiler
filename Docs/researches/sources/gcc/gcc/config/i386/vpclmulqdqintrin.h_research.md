# Research: sources/gcc/gcc/config/i386/vpclmulqdqintrin.h

## Purpose
This header provides vector carry-less multiplication intrinsics for 256-bit and 512-bit x86 vectors in GCC. It is the wide-vector companion to the 128-bit PCLMUL surface in `wmmintrin.h`.

## Important APIs/Data Structures
The exported APIs are `_mm512_clmulepi64_epi128` and `_mm256_clmulepi64_epi128`. Each takes two vector operands plus an immediate selector and forwards to `__builtin_ia32_vpclmulqdq_v8di` or `__builtin_ia32_vpclmulqdq_v4di`. The visible data types are `__m512i` and `__m256i`.

## Control Flow
The file first enforces inclusion through `<immintrin.h>`. It then has two feature-gated sections: one enables `target("vpclmulqdq,avx512f")` for the 512-bit wrapper, and a second enables `target("vpclmulqdq")` for the 256-bit wrapper. Each immediate-based API uses inline-vs-macro split behavior under `__OPTIMIZE__`.

## Dependencies
Dependencies include `<immintrin.h>`, GCC vector typedefs, VPCLMULQDQ backend builtins, and AVX-512F for the 512-bit form. The file also relies on `__OPTIMIZE__` for the immediate operand wrapper strategy.

## Integration Points
`sources/gcc/gcc/config/i386/immintrin.h` includes this header. It complements `_mm_clmulepi64_si128` from `wmmintrin.h`, giving the x86 intrinsic stack a consistent carry-less multiply surface across 128/256/512-bit widths.

## Risks
The split gating between 512-bit and 256-bit forms can create feature asymmetry if one builtin family evolves without the other. As with other immediate-based intrinsics, incorrect constant handling is another maintenance risk.

## Test/Build Signals
The header's two `#pragma GCC target` sections and the direct-include guard are the main build signals. Good coverage should compile both widths, exercise optimized and non-optimized builds, and verify consistency with the older PCLMUL API in `wmmintrin.h`.

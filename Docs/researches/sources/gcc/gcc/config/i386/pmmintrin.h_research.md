# Research: sources/gcc/gcc/config/i386/pmmintrin.h

## Purpose
This is GCC’s SSE3 intrinsic header. It adds SSE3 arithmetic/shuffle/load helpers, denormals-zero control macros, and pulls in `mwaitintrin.h` as part of the exposed interface.

## Important APIs/Data Structures
Important macros are `_MM_DENORMALS_ZERO_MASK`, `_MM_DENORMALS_ZERO_ON`, `_MM_DENORMALS_ZERO_OFF`, `_MM_SET_DENORMALS_ZERO_MODE`, and `_MM_GET_DENORMALS_ZERO_MODE`. Representative APIs include `_mm_addsub_ps`, `_mm_hadd_ps`, `_mm_hsub_ps`, `_mm_movehdup_ps`, `_mm_moveldup_ps`, `_mm_addsub_pd`, `_mm_hadd_pd`, `_mm_hsub_pd`, `_mm_loaddup_pd`, `_mm_movedup_pd`, and `_mm_lddqu_si128`.

## Control Flow
The header includes `emmintrin.h` and `mwaitintrin.h`, then conditionally enables `sse3` with a target pragma. After that it defines a series of inline wrappers over SSE3 builtins and a few convenience macros for MXCSR denormals-zero control.

## Dependencies
It depends on SSE2 definitions from `emmintrin.h`, monitor/mwait wrappers from `mwaitintrin.h`, and GCC builtins such as `__builtin_ia32_addsubps` and `__builtin_ia32_lddqu`. Availability is keyed off `__SSE3__`.

## Integration Points
`pmmintrin.h` is one stage in the standard x86 intrinsic ladder that `immintrin.h` includes. By also including `mwaitintrin.h`, it couples some non-vector power-management intrinsics into the SSE3 surface.

## Risks
The mixed inclusion of `mwaitintrin.h` means changes here can affect more than pure SSE3 math. MXCSR control macros are also easy to misuse if users assume they are portable beyond x86 or beyond the exact control-bit definitions.

## Test/Build Signals
Compile tests should cover the MXCSR macros, representative SSE3 builtins, and inclusion from both direct and umbrella headers. Runtime tests are useful for shuffle/arithmetic correctness and denormals-zero behavior.

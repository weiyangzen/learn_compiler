# Research: sources/gcc/gcc/config/i386/shaintrin.h

## Purpose
This header exposes SHA-1 and SHA-256 x86 intrinsics in GCC. It is the user-facing adapter between `<immintrin.h>` and the backend `__builtin_ia32_*` SHA operations.

## Important APIs/Data Structures
The main APIs are `_mm_sha1msg1_epu32`, `_mm_sha1msg2_epu32`, `_mm_sha1nexte_epu32`, `_mm_sha1rnds4_epu32`, `_mm_sha256msg1_epu32`, `_mm_sha256msg2_epu32`, and `_mm_sha256rnds2_epu32`. All use `__m128i` as the visible vector type. `_mm_sha1rnds4_epu32` is notable because its third operand is an immediate and therefore gets both an inline form and a macro fallback.

## Control Flow
The header contains only compile-time control flow. It first enforces inclusion through `<immintrin.h>`, then conditionally pushes `target("sha")` when `__SHA__` is not active. For the immediate-based SHA-1 rounds intrinsic it selects an inline definition under `__OPTIMIZE__` and a macro form otherwise so constant immediates can still reach the builtin.

## Dependencies
Dependencies are the `<immintrin.h>` umbrella, GCC vector typedefs, and SHA builtins such as `__builtin_ia32_sha1msg1` and `__builtin_ia32_sha256rnds2`. The file also relies on GCC's `__OPTIMIZE__` convention for choosing inline-vs-macro immediate wrappers.

## Integration Points
`sources/gcc/gcc/config/i386/immintrin.h` includes this file. The wrappers feed directly into the i386 backend's SHA instruction lowering and are expected to be consumed by user code, tests, and libraries that implement SHA acceleration with Intel/AMD-compatible intrinsics.

## Risks
The immediate-based `_mm_sha1rnds4_epu32` interface is easy to misuse if callers do not pass a compile-time constant. More broadly, the header performs no runtime capability checks, so projects that need portable binaries must layer CPU dispatch outside the intrinsic calls.

## Test/Build Signals
Successful use requires `_IMMINTRIN_H_INCLUDED` and either an already enabled `__SHA__` target or acceptance of `#pragma GCC target("sha")`. The file's macro fallback pattern is a typical GCC signal that build coverage should include both optimized and non-optimized compilation modes.

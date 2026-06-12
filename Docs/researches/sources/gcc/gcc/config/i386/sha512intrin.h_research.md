# Research: sources/gcc/gcc/config/i386/sha512intrin.h

## Purpose
This header adds GCC intrinsic wrappers for the x86 SHA-512 instruction subset. It lets front-end code request SHA-512 message schedule and round operations through typed vector intrinsics instead of backend-specific builtins.

## Important APIs/Data Structures
The exported APIs are `_mm256_sha512msg1_epi64`, `_mm256_sha512msg2_epi64`, and `_mm256_sha512rnds2_epi64`. They operate on `__m256i` and `__m128i` vector types and forward directly to `__builtin_ia32_vsha512msg1`, `__builtin_ia32_vsha512msg2`, and `__builtin_ia32_vsha512rnds2`.

## Control Flow
There is no runtime branching. The file only performs compile-time feature gating: if `__SHA512__` is absent it temporarily enables `target("sha512")`, defines the inline wrappers, and then pops the target options.

## Dependencies
The header may only be reached through `<immintrin.h>`, enforced by `_IMMINTRIN_H_INCLUDED`. It depends on GCC's x86 vector typedefs (`__m128i`, `__m256i`) and the corresponding SHA-512 backend builtins.

## Integration Points
`sources/gcc/gcc/config/i386/immintrin.h` includes this file, making the wrappers part of GCC's main x86 SIMD intrinsic umbrella. The backend must recognize the SHA-512 builtins and lower them to the ISA instructions selected by the `sha512` target feature.

## Risks
The file is intentionally thin, so most risk sits in feature availability and correct builtin lowering. Callers still need external CPU dispatch if they target binaries that may run on machines without SHA-512 support; this header only handles compilation-time enabling.

## Test/Build Signals
The direct-include error and target push/pop logic are the main build guards. A healthy build path requires `<immintrin.h>` to define the vector types and the i386 backend to accept the `sha512` target string. Since there are no local assertions or tests, coverage depends on intrinsic compilation tests and execution tests elsewhere in GCC's testsuite.

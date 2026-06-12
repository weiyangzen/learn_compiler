# Research: sources/gcc/gcc/config/i386/vaesintrin.h

## Purpose
This header exposes vector AES intrinsics for 256-bit and 512-bit widths in GCC. It extends the older AES-NI API shape from `wmmintrin.h` into wider SIMD forms backed by VAES instructions.

## Important APIs/Data Structures
The 256-bit APIs are `_mm256_aesdec_epi128`, `_mm256_aesdeclast_epi128`, `_mm256_aesenc_epi128`, and `_mm256_aesenclast_epi128`. The 512-bit APIs are `_mm512_aesdec_epi128`, `_mm512_aesdeclast_epi128`, `_mm512_aesenc_epi128`, and `_mm512_aesenclast_epi128`. These wrappers operate on `__m256i` and `__m512i` and map directly to `__builtin_ia32_vaes*` builtins.

## Control Flow
The file has two compile-time gating phases. The first enables `target("vaes")` for the 256-bit wrappers. The second enables `target("vaes,avx512f")` when either VAES or AVX-512F is absent, then defines the 512-bit wrappers and later restores the target options.

## Dependencies
The header depends on GCC vector types and VAES backend builtins. Unlike several neighboring crypto headers, it does not enforce inclusion through `<immintrin.h>` with a direct-include error, but it is still intended to participate in the x86 intrinsic include stack.

## Integration Points
`sources/gcc/gcc/config/i386/immintrin.h` includes this file, so these wrappers integrate with GCC's standard x86 intrinsic umbrella. Functionally they complement the 128-bit AES intrinsics in `wmmintrin.h`.

## Risks
The lack of a direct-include guard makes this file slightly different from adjacent intrinsic headers and could allow less controlled include ordering. Feature-split maintenance is another risk: 256-bit and 512-bit support depend on different target strings, so backend feature coverage must stay synchronized.

## Test/Build Signals
The two target pragma blocks are the clearest build markers. Tests should verify both widths independently, especially configurations with VAES but without AVX-512F, and should compare the API surface against the older AES intrinsics in `wmmintrin.h`.

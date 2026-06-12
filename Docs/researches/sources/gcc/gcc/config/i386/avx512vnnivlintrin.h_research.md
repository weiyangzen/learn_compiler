# Research: sources/gcc/gcc/config/i386/avx512vnnivlintrin.h

## Purpose
Supplies AVX-512 VNNI intrinsics for 128-bit and 256-bit vectors when AVX-512VL is available. It extends the same dot-product API family as the 512-bit header to narrower vector widths.

## Important APIs/Data Structures
- 256-bit intrinsics such as `_mm256_dpbusd_epi32`, `_mm256_dpwssds_epi32`
- 128-bit intrinsics such as `_mm_dpbusd_epi32`, `_mm_dpwssds_epi32`
- Masked and mask-zero variants using `__mmask8`
- Feature gate: `#pragma GCC target("avx512vnni,avx512vl")`

## Control Flow
The file conditionally enables the VNNI+VL target, then defines wrappers and a few macro forms for immediate forwarding to `__builtin_ia32_vpdp*` builtins. The 256-bit APIs use `__v8si`; the 128-bit APIs use `__v4si`.

## Dependencies
Requires `<immintrin.h>`, AVX/AVX-512 type definitions, and builtin support for both VNNI and VL encodings.

## Integration Points
This header bridges user code written against Intel intrinsic spellings to GCC's x86 backend builtins. It also relies on mask conventions shared with other AVX-512VL headers.

## Risks
The file mixes macros and inline functions, so diagnostics and constant-expression behavior differ across intrinsics. Using `__mmask8` for 128-bit and 256-bit forms is easy to misuse if callers assume mask width follows vector byte width.

## Test/Build Signals
Compile tests should cover both 128-bit and 256-bit spellings, masked forms, and correct emission under `-mavx512vnni -mavx512vl`. Assembly checks should show the narrower `vpdp*` encodings rather than 512-bit forms.

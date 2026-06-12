# Research: sources/gcc/gcc/config/i386/avx512ifmaintrin.h

## Purpose
This header exposes the 512-bit AVX-512 IFMA intrinsic wrappers for 52-bit fused multiply-add operations on packed unsigned 64-bit lanes. It is a small, focused adapter between Intel intrinsic names and GCC's IFMA builtins.

## Important APIs and Data Structures
- Primary data type is `__m512i`, with lane mask type `__mmask8`.
- The functional surface is only six intrinsics: `_mm512_madd52lo_epu64`, `_mm512_madd52hi_epu64`, plus masked and mask-zero variants for both low and high forms.
- All six wrappers route to either `__builtin_ia32_vpmadd52luq512_*` or `__builtin_ia32_vpmadd52huq512_*`, using `__v8di` as the builtin vector shape.

## Control Flow
- The header enforces inclusion through `<immintrin.h>`.
- If `__AVX512IFMA__` is absent, it temporarily pushes a target block with `#pragma GCC target("avx512ifma")`.
- Each intrinsic is a single inline return statement that forwards vectors and masks into the corresponding builtin; unmasked forms synthesize an all-ones mask, while mask-zero forms use dedicated `_maskz` builtins.

## Dependencies
- Requires GCC's definition of `__m512i`, `__mmask8`, and the IFMA builtins from the x86 backend.
- Depends on the `__AVX512IFMA__` feature macro or on the compiler accepting the temporary target pragma.
- Relies on `<immintrin.h>` for type and include-order setup.

## Integration Points
- Integrated into the x86 intrinsic umbrella through `<immintrin.h>`.
- Serves big-integer and modular arithmetic users that want direct access to VPMADD52 instructions without using raw builtins.
- Couples tightly to GCC backend builtin naming; any backend rename or signature drift would immediately surface here.

## Risks
- The API surface is tiny, so functional risk is low, but any mistake in lane ordering or low-vs-high builtin selection would be semantically severe.
- Because the wrappers are pure forwarding shims, there is no local validation of operand ranges or any guard against misuse in non-IFMA-capable deployments beyond compile-time target handling.
- Masked passthrough semantics depend entirely on builtin behavior, so regressions would likely appear only in target-specific tests.

## Test/Build Signals
- Direct inclusion emits a compile-time error.
- Builds without `__AVX512IFMA__` rely on the pragma-target fallback path, which is an immediate signal that this header is designed for per-function target enablement.
- Successful compilation against both unmasked and masked forms is the main build signal; there is no independent algorithmic code to unit test inside the header.

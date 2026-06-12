# Research: sources/gcc/gcc/config/i386/fma4intrin.h

## Purpose
This header implements GCC's public intrinsic wrappers for AMD FMA4 instructions. It exposes packed and scalar fused multiply-add/subtract forms for 128-bit and 256-bit floating-point vectors.

## Important APIs/data structures
- 128-bit APIs: `_mm_macc_*`, `_mm_msub_*`, `_mm_nmacc_*`, `_mm_nmsub_*`, `_mm_maddsub_*`, `_mm_msubadd_*`
- 256-bit APIs: `_mm256_macc_*`, `_mm256_msub_*`, `_mm256_nmacc_*`, `_mm256_nmsub_*`, `_mm256_maddsub_*`, `_mm256_msubadd_*`
- Vector types: `__m128`, `__m128d`, `__m256`, `__m256d`

## Control flow
1. Requires inclusion through `<x86intrin.h>`.
2. Includes `ammintrin.h` because the FMA4 surface depends on earlier AMD/SSE definitions.
3. Temporarily enables `target("fma4")` if `__FMA4__` is not active.
4. Each intrinsic is an inline wrapper over one backend builtin, sometimes negating one operand to synthesize subtract or negated forms instead of using a distinct builtin.
5. Restores prior target options at the end.

## Dependencies
- Depends on `ammintrin.h` and the vector types defined there and in earlier x86 headers.
- Uses builtins such as `__builtin_ia32_vfmaddps`, `__builtin_ia32_vfmaddpd256`, and `__builtin_ia32_vfmaddsubps256`.

## Integration points
- Public frontend API for AMD-specific FMA4 code.
- Coupled to backend recognition of the FMA4 ISA extension and to the intrinsic builtin registry.

## Risks
- FMA4 is niche and largely superseded by FMA3, so it is susceptible to bit-rot if tests are sparse.
- Several operations are encoded by operand negation around a shared builtin; semantic mistakes here would silently affect multiple public APIs.
- Runtime CPU support remains the caller's responsibility despite compile-time target enabling.

## Test/build signals
- Successful inclusion via `<x86intrin.h>` is the basic build signal.
- Useful regression signals are codegen tests that distinguish packed/scalar variants and validate the negated forms map to the intended FMA4 instructions.

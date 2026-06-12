# Research: sources/gcc/gcc/config/i386/fmaintrin.h

## Purpose
This header exposes the standard FMA3 intrinsic API for Intel/AMD fused multiply-add instructions. It covers scalar and vector single/double-precision forms, including additive/subtractive and negated variants.

## Important APIs/data structures
- `_mm_fmadd_*`, `_mm256_fmadd_*`
- `_mm_fmsub_*`, `_mm256_fmsub_*`
- `_mm_fnmadd_*`, `_mm256_fnmadd_*`
- `_mm_fnmsub_*`, `_mm256_fnmsub_*`
- `_mm_fmaddsub_*`, `_mm256_fmaddsub_*`
- `_mm_fmsubadd_*`, `_mm256_fmsubadd_*`

## Control flow
1. Rejects direct inclusion outside `<immintrin.h>`.
2. Pushes `target("fma")` if `__FMA__` is not already set.
3. Declares many always-inline wrappers that map directly to specific FMA builtins such as `__builtin_ia32_vfmaddps256` or `__builtin_ia32_vfnmsubsd3`.
4. Some mixed add/sub forms are implemented by reusing the `vfmaddsub` builtins with a negated third operand.
5. Pops the temporary target state.

## Dependencies
- Depends on the broader AVX/IMMINTRIN type environment.
- Relies on GCC backend builtins for FMA scalar and packed operations across 128-bit and 256-bit widths.

## Integration points
- Central frontend interface for portable FMA3-enabled numeric code.
- Must stay synchronized with backend builtin signatures and instruction predicates.
- Frequently used by optimized math libraries and vectorized kernels.

## Risks
- Immediate semantics are simple here, but packed/scalar and negated-form mixups would create silent numeric differences.
- FMA contraction semantics are user-visible; changing wrappers could affect rounding behavior relative to non-fused code.
- Like other ISA headers, compile-time enablement does not imply runtime availability.

## Test/build signals
- Successful compilation through `<immintrin.h>` is required.
- Strong signals come from codegen tests checking the correct `vfmadd*`/`vfmsub*` instruction families and from runtime numeric tests on supported hardware.

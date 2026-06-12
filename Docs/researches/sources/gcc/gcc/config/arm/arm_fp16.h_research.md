# Research: sources/gcc/gcc/config/arm/arm_fp16.h

## Purpose
`arm_fp16.h` exposes scalar FP16 ACLE intrinsics for ARM targets with half-precision arithmetic support. It wraps arithmetic, conversion, fused-multiply, rounding, and square-root operations in always-inline functions.

## Important APIs/Data Structures
- `typedef __fp16 float16_t;`
- The API surface includes arithmetic (`vaddh_f16`, `vsubh_f16`, `vmulh_f16`, `vdivh_f16`, `vabsh_f16`, `vnegh_f16`), conversions (`vcvtah_*`, `vcvth_*`, `vcvth_n_*`, `vcvtmh_*`, `vcvtnh_*`, `vcvtph_*`), fused operations (`vfmah_f16`, `vfmsh_f16`), min/max (`vmaxnmh_f16`, `vminnmh_f16`), rounding (`vrnd*` family), and `vsqrth_f16`.
- Many operations map to `__builtin_neon_*hf` or related scalar FP16 builtins.

## Control Flow
- The header globally includes `<stdint.h>`, pushes GCC target options, and applies `#pragma GCC target ("fpu=fp-armv8")`.
- All public APIs are gated by `__ARM_FEATURE_FP16_SCALAR_ARITHMETIC`.
- Simple arithmetic helpers use C operators directly where that is sufficient; more specialized behavior uses dedicated builtins.
- The file ends by popping target options so the pragma scope is limited to the header-provided intrinsics.

## Dependencies
- Depends on `__fp16`, `<stdint.h>`, and `__ARM_FEATURE_FP16_SCALAR_ARITHMETIC`.
- Relies on many GCC NEON scalar builtins such as `__builtin_neon_vabshf`, `__builtin_neon_vfmahf`, `__builtin_neon_vrndxhf`, and several conversion builtins.
- Uses `#pragma GCC push_options/pop_options` and target pragmas.

## Integration Points
- User code includes this header for scalar half-precision intrinsics.
- Backend builtin/type support must match the scalar FP16 builtin names and the `__fp16` type semantics.
- `arm.h` feature macros such as `TARGET_FP16` and `TARGET_VFP_FP16INST` are upstream capability signals for environments expected to use this header.

## Risks
- The header forces a temporary FPU target option, so it depends on pragma handling being consistent across inclusion contexts.
- Some functions use plain C arithmetic while others use dedicated builtins; semantic drift could occur if language-level FP16 operations and builtin lowering diverge.
- The API is feature-gated only by scalar FP16 arithmetic support, not by every individual subfeature, so backend support assumptions must remain aligned.

## Test/Build Signals
- Compile tests should confirm the pragma-scoped target attribute is sufficient to parse and lower the intrinsics.
- Coverage should include arithmetic, conversion, fused, rounding, and square-root families.
- Tests should verify the header becomes inert when `__ARM_FEATURE_FP16_SCALAR_ARITHMETIC` is absent.

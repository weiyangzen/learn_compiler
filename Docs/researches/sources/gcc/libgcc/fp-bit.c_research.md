# Research: sources/gcc/libgcc/fp-bit.c

## Purpose
`fp-bit.c` is libgcc’s software binary floating-point runtime for targets without full hardware floating support. It implements packing/unpacking, arithmetic, comparisons, integer conversions, sign changes, and precision conversions for float, double, and selected TF/XF modes.

## Important APIs/data structures
- Core internal representation: `fp_number_type`, manipulated through `pack_d` and `unpack_d`.
- Arithmetic helpers: `_fpadd_parts`, `_fpmul_parts`, and `_fpdiv_parts`.
- Comparison helpers: `__fpcmp_parts`, `compare`, `_eq_f2`, `_ne_f2`, `_gt_f2`, `_ge_f2`, `_lt_f2`, `_le_f2`, and `_unord_f2`.
- Conversion helpers: `si_to_float`, `usi_to_float`, `float_to_si`, `float_to_usi`, `sf_to_df`, `df_to_sf`, `sf_to_tf`, `df_to_tf`, `tf_to_df`, `tf_to_sf`, plus `__make_fp`, `__make_dp`, and `__make_tp`.
- Extended-float stub mode exports aborting placeholder functions when the target cannot really support XF/TF operations.

## Control flow
- Every public arithmetic/comparison routine first unpacks raw bits into `fp_number_type`, performs logic in normalized form, then repacks the result.
- `pack_d` and `unpack_d` centralize classification of zero, denormal, infinity, signaling/quiet NaN, guard-bit rounding, exponent biasing, and endianness adjustments.
- Arithmetic handles special values first, then performs normalized mantissa operations using guard bits to defer rounding until packing.
- Integer and precision conversions mostly construct or consume the normalized representation directly rather than routing through libc.

## Dependencies
- Includes GCC target configuration headers and `fp-bit.h`.
- Depends on many mode/layout macros from the header, including exponent widths, fraction widths, guard-bit constants, and symbol renaming macros.
- Uses compiler builtins such as `__builtin_clz*`; falls back to `__clzsi2` if needed.

## Integration points
- Built in many variants controlled by `FLOAT`, `TFLOAT`, `FLOAT_ONLY`, `FINE_GRAINED_LIBRARIES`, and specific `L_*` selectors.
- Supplies the classic libgcc ABI helpers like `__addsf3`, `__muldf3`, `__eqsf2`, `__floatsidf`, and many more through header renaming.
- Acts as the fallback path when hardware FP instructions or target-specific runtime helpers are unavailable.

## Risks
- The code deliberately omits dynamic rounding-mode control and exception delivery, so it is IEEE-754-like rather than a full floating-environment implementation.
- Guard-bit and denormal handling are subtle; small changes can cause cross-target ABI regressions.
- Some operations, especially multiply/divide on narrow machines or TF paths, use bit-at-a-time algorithms that are correct but slow.

## Test/build signals
- Correct builds depend on the right header-selected variant being compiled for each symbol set.
- Strong validation signals include IEEE corner cases: NaNs, infinities, signed zero, denormals, round-to-nearest ties, and cross-precision conversions.
- The stub branch for unsupported extended modes should only appear on targets intentionally configured that way; unexpected aborting symbols are a configuration red flag.

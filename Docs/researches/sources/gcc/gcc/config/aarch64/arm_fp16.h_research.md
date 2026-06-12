# Research: sources/gcc/gcc/config/aarch64/arm_fp16.h

## Purpose
This header provides GCC's scalar AArch64 FP16 ACLE intrinsic interface. It exposes the `float16_t` user type and a broad set of always-inline scalar half-precision operations covering arithmetic, comparisons, conversions, reciprocal/rsqrt estimates, rounding modes, and fused multiply-add/subtract.

## Important APIs/Data Structures
The main public type is `typedef __fp16 float16_t;`, declared inside a `#pragma GCC target ("+nothing+fp16")` region so the whole API is tied to FP16-capable code generation.

The API surface is organized by operand count:

- One-operand operations: absolute value, zero comparisons, integer/FP conversions, integer rounding modes, negation, reciprocal/rsqrt estimates, square root, and scalar rounding intrinsics such as `vabsh_f16`, `vcvth_*`, `vcvtah_*`, `vcvtmh_*`, `vcvtnh_*`, `vcvtph_*`, `vrecpeh_f16`, `vrnd*h_f16`, `vrsqrteh_f16`, `vsqrth_f16`.
- Two-operand operations: arithmetic, pairwise comparisons, scaled conversions, extrema, multiply, reciprocal-step, and rsqrt-step helpers such as `vaddh_f16`, `vabdh_f16`, `vceqh_f16`, `vcgeh_f16`, `vcvth_n_*`, `vcvth_n_*_f16`, `vdivh_f16`, `vmaxh_f16`, `vminh_f16`, `vmulh_f16`, `vmulxh_f16`, `vrecpsh_f16`, `vrsqrtsh_f16`, `vsubh_f16`.
- Three-operand operations: `vfmah_f16` and `vfmsh_f16`.

The implementation style splits between direct C operators for simple operations and explicit AArch64 builtins for semantics that require specific instruction selection or rounding behavior.

Comparison intrinsics return `uint16_t`, matching the scalar predicate-like mask convention used by these ACLE forms.

## Control Flow
There is almost no runtime control flow. Each intrinsic is an always-inline wrapper that either:

- applies a native C operator such as `+`, `-`, `*`, `/`, or unary negation, or
- forwards directly to a specific GCC builtin for the required FP16 instruction semantics.

The meaningful control organization is declarative. The file groups intrinsics into one-, two-, and three-operand sections, and the `#pragma GCC target ("+nothing+fp16")` block ensures all wrappers are compiled in an FP16-enabled context before options are restored with `#pragma GCC pop_options`.

Some naming families encode semantic variants rather than control branches. For example:

- `vcvth_*` performs truncating conversions.
- `vcvtah_*`, `vcvtmh_*`, `vcvtnh_*`, and `vcvtph_*` express round-to-nearest-away, floor, round-to-nearest, and ceil style conversions.
- `vrnd*` wrappers expose several architectural rounding behaviors at half precision.

## Dependencies
The header depends on `<stdint.h>` for fixed-width integer types used throughout conversion and comparison signatures.

It also depends on GCC support for the `__fp16` scalar type and on a large set of AArch64 builtins such as `__builtin_aarch64_abshf`, `__builtin_aarch64_floathihf`, `__builtin_aarch64_fix_trunchfsi`, `__builtin_aarch64_roundhf`, `__builtin_aarch64_fmaxhf`, `__builtin_aarch64_fcvtzshf`, `__builtin_aarch64_fmahf`, and many others.

Per-header target pragma support is again essential, because the API is only valid when the FP16 architectural extension is enabled.

## Integration Points
This header is the public scalar FP16 ACLE layer used directly by user programs targeting AArch64.

It integrates with GCC's builtin lowering so that user-visible ACLE names map onto backend-recognized FP16 operations and, ultimately, on the right architectural instructions.

The file also connects to the backend's user-visible `__fp16` type support. Any change in how the backend models half precision would surface here through the exposed `float16_t` alias and builtin contracts.

## Risks
The API surface is large and repetitive, which raises copy/paste risk. A single wrong builtin binding in one wrapper could silently give the wrong rounding mode, comparison semantics, or signed/unsigned conversion behavior.

Several wrappers intentionally use plain C operators while others use builtins. That split assumes the compiler will still produce the intended FP16 semantics under the forced target options; changing one side of the split may affect instruction specificity or exception/rounding behavior.

The scalar comparison wrappers return `uint16_t` masks rather than C `bool`. That is a deliberate ACLE contract and easy to break accidentally if signatures are simplified.

The `*_n_*` conversion families carry immediate-scaling semantics through an `int` parameter that the builtin must interpret correctly. Mismatches here would likely appear as wrong-code rather than parse failures.

## Test/Build Signals
Good build signals include successful inclusion in AArch64-targeted C/C++ tests and clean inlining of the full wrapper set.

Important regression coverage would include:

- compile tests for every naming family, especially signed vs. unsigned and truncating vs. rounding conversions;
- assembly checks that builtin-backed wrappers select FP16 instructions;
- semantic tests for comparison result shape, rounding variants, reciprocal/rsqrt helpers, and fused multiply-add/subtract behavior.

Because many functions are thin wrappers, the most valuable signals are instruction-selection tests and small runtime conformance checks rather than just syntax coverage.

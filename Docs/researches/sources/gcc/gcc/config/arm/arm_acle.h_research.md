# Research: sources/gcc/gcc/config/arm/arm_acle.h

## Purpose
`arm_acle.h` provides the non-NEON ARM ACLE intrinsic surface exposed to user code. It wraps GCC ARM builtins in inline functions or statement-expression macros and conditionally exposes operations based on architecture feature macros.

## Important APIs/Data Structures
- `_GCC_ARM_ACLE_ROR_FN` and `_GCC_ARM_ACLE_DATA_ALIAS` generate rotate, count-leading, byte-swap, reverse, and bit-reverse helpers such as `__ror`, `__clz`, `__rev`, `__rev16`, and `__rbit`.
- Coprocessor intrinsic wrappers include `__arm_cdp`, `__arm_ldc`, `__arm_mcr`, `__arm_mrc`, plus `*2`, `mcrr`, and `mrrc` variants for later architectures.
- SIMD32 typedefs `int16x2_t`, `uint16x2_t`, `int8x4_t`, and `uint8x4_t` back the `__ARM_FEATURE_SIMD32` wrappers.
- SIMD32 APIs include arithmetic, halving, saturating, packing, accumulate, and multiply helpers such as `__qadd8`, `__uhsub16`, `__smlad`, and `__sel`.
- Saturation APIs `__ssat`, `__usat`, `__ssat16`, and `__usat16` use `__builtin_sat_imm_check` before builtin dispatch.
- Q-bit APIs expose `__saturation_occurred`, `__set_saturation_occurred`, and `__ignore_saturation`.
- DSP helpers include `__qadd`, `__qsub`, `__qdbl`, and several `__smla*` forms.
- CRC helpers `__crc32*` and `__crc32c*` are wrapped under a temporary `#pragma GCC target`.

## Control Flow
- The header first defines generic rotate and data helper macros, then instantiates scalar ACLE utilities.
- Architecture guards progressively enable coprocessor operations for ARM state, ARMv5+, and ARMv6+/5TE subsets.
- `__ARM_FEATURE_SIMD32`, `__ARM_FEATURE_SAT`, `__ARM_FEATURE_QBIT`, `__ARM_FEATURE_DSP`, and `__ARM_FEATURE_CRC32` each open feature-specific blocks.
- Most APIs are direct inline passthroughs to `__builtin_arm_*` or generic builtins; a few use fallback C expressions, such as manual `rev16` for pre-ARMv6 and 64-bit CRC composition through two 32-bit CRC steps.
- Saturating macros and Q-bit macros use statement expressions instead of inline functions because the builtins require immediate checking or current-function context.

## Dependencies
- Includes `<stdint.h>`.
- Depends on many predefined feature macros such as `__ARM_ARCH`, `__thumb__`, `__thumb2__`, `__ARM_FEATURE_SIMD32`, `__ARM_FEATURE_CRC32`, `__ARM_FP`, and `__ARM_32BIT_STATE`.
- Relies on GCC builtins including `__builtin_arm_*`, `__builtin_bswap*`, `__builtin_clz*`, `__builtin_clrsb*`, and `__builtin_sat_imm_check`.

## Integration Points
- User C/C++ code includes this header to access standardized ACLE intrinsics.
- Backend builtin registration must match the names and signatures used here, especially for the SIMD32, DSP, coprocessor, and CRC wrappers.
- The Q-bit and APSR/GE semantics tie this header to backend support for saturation state tracking.

## Risks
- The header mixes inline functions and GNU statement expressions, so portability outside GCC is intentionally low.
- Feature gating is precise; wrong predefined macros would expose unsupported instructions or hide valid ones.
- Several APIs depend on immediate-operand constraints checked only through builtins, making semantic mismatches easy if backend definitions drift.
- Coprocessor and CRC sections use architecture- and state-specific guards that could be easy to break during refactoring.

## Test/Build Signals
- Parsing this header successfully requires GNU extensions and ARM predefined macros in the right combinations.
- Build/test coverage should include scalar ACLE wrappers, DSP/SIMD32 intrinsics, saturation/Q-bit behavior, coprocessor intrinsics, and CRC targets with and without `__ARM_FP`.
- Negative tests are important for preprocessor gating, especially for unsupported architecture levels or Thumb state restrictions.

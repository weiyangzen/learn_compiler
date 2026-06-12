# Research: sources/gcc/gcc/config/aarch64/arm_private_fp8.h

## Purpose
Defines helper types and bitfield-manipulation macros for Arm FP8 support on AArch64. It is a private support header shared by the public NEON/SVE/SME headers rather than a standalone interface.

## Important APIs/Data Structures
Key definitions are `mfloat8_t`, `fpm_t`, enums `__ARM_FPM_FORMAT` and `__ARM_FPM_OVERFLOW`, plus macros such as `__arm_fpm_init`, `__arm_set_fpm_src1_format`, `__arm_set_fpm_dst_format`, and scaling/overflow setters that pack configuration into a `uint64_t`.

## Control Flow
No runtime control flow exists. Preprocessor checks reject standalone inclusion unless `_AARCH64_NEON_H_` or `_ARM_SVE_H_` is already set, then the macros perform pure bitfield rewrites on an FP8 parameter word.

## Dependencies
Depends on `stdint.h` and compiler-provided scalar type `__mfp8`. The include contract ties it to `arm_neon.h`, `arm_sve.h`, or `arm_sme.h`.

## Integration Points
The public Arm intrinsic headers include this file before exposing FP8 builtins. Backend builtin lowering must interpret the `fpm_t` encoding the same way these macros construct it.

## Risks
The API is macro-based and encodes fields by hard-coded bit positions, so backend/header drift is the main risk. Because it is private, accidental direct inclusion is intentionally blocked to avoid unsupported compilation environments.

## Test/Build Signals
Expected signals are compile-only intrinsic tests that build FP8 operations and verify `fpm_t` helpers are available under NEON/SVE/SME headers. The header itself has no executable logic beyond preprocessing and macro expansion.

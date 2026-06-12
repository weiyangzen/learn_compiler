# Research: sources/gcc/gcc/config/arm/arm_cmse.h

## Purpose
`arm_cmse.h` provides the ARMv8-M Security Extensions intrinsic interface. It defines address-inspection result structures, TT/TTT/TTA/TTAT probe wrappers, non-secure function-pointer helpers, and checked-address utilities.

## Important APIs/Data Structures
- `cmse_address_info_t` is a union of an `unsigned value` and a bitfield struct describing MPU/SAU/IDAU region information and access permissions.
- The bitfield layout changes for `__ARM_BIG_ENDIAN` versus little-endian builds.
- `__cmse_fptr` models a function pointer accepted by TT-style helpers.
- `cmse_TT_fptr`, `cmse_TTT_fptr`, `cmse_TTA_fptr`, and `cmse_TTAT_fptr` cast function pointers into the intrinsic path.
- `cmse_TT`, `cmse_TTT`, `cmse_TTA`, and `cmse_TTAT` are inline wrappers over TT-family inline assembly.
- `cmse_nonsecure_caller`, `cmse_nsfptr_create`, and `cmse_is_nsfptr` support non-secure entry/caller handling.
- `cmse_check_address_range` and `cmse_check_pointed_object` expose checked pointer validation.

## Control Flow
- The entire useful API is gated under `__ARM_FEATURE_CMSE & 1`.
- After including `<stddef.h>`, the header selects big-endian or little-endian bitfield layout for `cmse_address_info_t`.
- `__CMSE_TT_ASM(flags)` is a macro template that emits inline assembly for `tt`, `ttt`, `tta`, or `ttat` and returns a `cmse_address_info_t`.
- Additional APIs under `__ARM_FEATURE_CMSE & 2` expose SAU/IDAU-aware operations and non-secure caller/pointer utilities.
- The checked-address API declares `cmse_check_address_range` but does not define it here, implying an external runtime or builtin implementation.

## Dependencies
- Depends on `__ARM_FEATURE_CMSE` and optionally `__ARM_BIG_ENDIAN`.
- Includes `<stddef.h>` when CMSE is active.
- Uses inline assembly and the builtin `__builtin_arm_cmse_nonsecure_caller`.
- Depends on integer type macros such as `__INTPTR_TYPE__` and GNU `__typeof__`.

## Integration Points
- ARM secure gateway code and CMSE-aware user code include this header directly.
- Backend support must honor TT-family mnemonics, non-secure caller detection, and the `cmse_check_address_range` interface.
- `arm.h` contains CMSE-related target feature flags and function-type bits such as `ARM_FT_CMSE_ENTRY`, which conceptually align with this API.

## Risks
- The endianness-specific bitfield packing is ABI-sensitive; mistakes would corrupt security attribute interpretation.
- Feature level `& 1` versus `& 2` changes API availability and structure fields, so partial CMSE support must be modeled carefully.
- `cmse_nsfptr_create` and `cmse_is_nsfptr` manipulate low pointer bits directly, making correctness architecture-dependent.
- The FIXME comment on `cmse_nonsecure_caller` indicates at least one desired diagnostic is not enforced here.

## Test/Build Signals
- Tests should validate both big-endian and little-endian `cmse_address_info_t` layouts where supported.
- Assembly tests should verify TT-family wrappers emit the expected mnemonics.
- CMSE level 1 and level 2 configurations need separate coverage because the public API differs.
- Pointer-tagging helpers and checked-address helpers should be covered by compile-time and runtime CMSE tests.

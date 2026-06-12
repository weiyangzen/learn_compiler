# Research: sources/gcc/gcc/config/arm/arm-d.cc

## Purpose
This file implements ARM-specific hooks for the GCC D frontend. Its scope is narrow: publish D builtin version identifiers for the current ARM configuration and expose `floatAbi` through `__traits(getTargetInfo, ...)`.

## Important APIs/data structures
- `arm_d_target_versions()` adds frontend-visible version tags such as `ARM`, `Thumb`, `ARM_HardFloat`, `ARM_SoftFloat`, and D-generic float tags.
- `arm_d_handle_target_float_abi()` maps `arm_float_abi` enum values to string literals `"hard"`, `"soft"`, or `"softfp"`.
- `arm_d_register_target_info()` registers a `d_target_info_spec` table containing the `floatAbi` handler.

## Control flow
- Version registration is simple flag-based branching over `TARGET_THUMB`, `TARGET_THUMB2`, `TARGET_HARD_FLOAT_ABI`, `TARGET_SOFT_FLOAT`, and `TARGET_HARD_FLOAT`.
- Target info registration constructs a small static handler table and hands it to `d_add_target_info_handlers`.
- The `floatAbi` query path is indirect: the D frontend asks for target info, which calls back into `arm_d_handle_target_float_abi`.

## Dependencies
- D frontend interfaces from `d/d-target.h` and `d/d-target-def.h`.
- ARM target globals such as `arm_float_abi` and Thumb/float capability flags from `arm-protos.h` and target headers.
- GCC tree builder `build_string_literal`.

## Integration points
- Selected through the D target hook macros defined in `arm-d.h`.
- Feeds conditional compilation in D source via version identifiers.
- Feeds reflection/introspection in D code through `getTargetInfo`.

## Risks
- The version strings are part of the frontend contract; renaming or omission could break user code that keys off these identifiers.
- Float ABI reporting must stay synchronized with the ARM backend's ABI selection logic.
- The file assumes the D frontend infrastructure exists; hook mismatches would surface at build time.

## Test/build signals
- D frontend target tests that inspect versions or `getTargetInfo("floatAbi")` are direct validation.
- Because the logic is table- and flag-driven, regressions would likely appear as wrong strings rather than crashes.

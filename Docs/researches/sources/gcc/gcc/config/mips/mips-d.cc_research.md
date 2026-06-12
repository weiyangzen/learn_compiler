# Research: sources/gcc/gcc/config/mips/mips-d.cc

## Purpose
This file provides MIPS-specific D frontend hooks for builtin version identifiers and target-info queries related to ABI width and floating-point ABI.

## Important APIs/Data Structures
- `mips_d_target_versions()` adds `MIPS64` or `MIPS32`, ABI-specific versions (`MIPS_O32`, `MIPS_EABI`, `MIPS_N32`, `MIPS_N64`, `MIPS_O64`), and float-ABI versions (`MIPS_HardFloat`/`D_HardFloat` or `MIPS_SoftFloat`/`D_SoftFloat`).
- `mips_d_handle_target_float_abi()` returns `"hard"`, `"soft"`, or `""`.
- `mips_d_register_target_info()` registers the `floatAbi` target-info handler.

## Control Flow
The D frontend calls these hooks during target initialization. Version emission branches on `TARGET_64BIT`, `mips_abi`, and hard/soft-float target flags. Target-info registration installs the `floatAbi` handler for later `__traits(getTargetInfo, ...)` use.

## Dependencies
- Depends on D frontend target hook headers and MIPS target macros/enums such as `mips_abi`, `ABI_*`, `TARGET_HARD_FLOAT_ABI`, and `TARGET_SOFT_FLOAT_ABI`.

## Integration Points
- Integrates with the D language version system and target-info query mechanism.

## Risks
- Hardcoded string outputs must remain aligned with the actual ABI and frontend expectations.
- If new MIPS ABI variants are introduced, this file would need explicit updates.

## Test/Build Signals
Signals include D frontend tests for emitted version identifiers and `floatAbi` queries under different MIPS ABI and float configurations.

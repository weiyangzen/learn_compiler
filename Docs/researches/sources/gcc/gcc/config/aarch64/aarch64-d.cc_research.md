# Research: sources/gcc/gcc/config/aarch64/aarch64-d.cc

## Purpose
This file implements the AArch64-specific hooks that GCC’s D front end uses to expose target identity and target-specific trait information. Its scope is intentionally narrow: it registers builtin version identifiers and a single `floatAbi` target-info handler.

## Important APIs/Data Structures
The two externally visible functions are `aarch64_d_target_versions()` and `aarch64_d_register_target_info()`. The file uses D front-end helpers from `d/d-target.h` and `d/d-target-def.h`, especially `d_add_builtin_version` and `d_add_target_info_handlers`. The local handler `aarch64_d_handle_target_float_abi()` returns a GCC `tree` built by `build_string_literal`.

## Control Flow
`aarch64_d_target_versions()` is called through the D target hook layer and unconditionally registers `"AArch64"` and `"D_HardFloat"`. `aarch64_d_register_target_info()` constructs a small `d_target_info_spec` array, maps the `"floatAbi"` query to `aarch64_d_handle_target_float_abi`, and hands the array to the D runtime hook registrar. The handler itself always returns `"hard"`.

## Dependencies
The file depends on GCC target-side headers (`config.h`, `tm_d.h`) plus D front-end hook interfaces. It does not compute ABI dynamically; the hard-float answer is baked into the implementation.

## Integration Points
`aarch64-d.h` exposes these functions and maps them onto `TARGET_D_CPU_VERSIONS` and `TARGET_D_REGISTER_CPU_TARGET_INFO`. D source code using builtin version conditions or `__traits(getTargetInfo, "floatAbi")` reaches this logic through the front end.

## Risks
The hard-coded `"hard"` answer is simple but brittle if AArch64 D support ever needs ABI variants that differ in floating-point calling convention. The file also assumes the D front end’s hook contracts and `tree` construction utilities remain stable.

## Test/Build Signals
Compilation validates the hook signatures against the D front-end interfaces. Functional confidence comes from D front-end tests that check builtin versions on AArch64 targets and validate `__traits(getTargetInfo, "floatAbi") == "hard"`.

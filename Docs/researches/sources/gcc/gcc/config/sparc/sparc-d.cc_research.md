# Research: sources/gcc/gcc/config/sparc/sparc-d.cc

## Purpose
This file provides SPARC-specific D front-end target metadata, covering CPU-version builtins and target-info reporting for floating-point ABI.

## Important APIs/Data Structures
- Exported hooks `sparc_d_target_versions` and `sparc_d_register_target_info`.
- Helper `sparc_d_handle_target_float_abi`.
- D target info table `d_target_info_spec`.

## Control Flow
`sparc_d_target_versions` publishes `SPARC` or `SPARC64`, optionally `SPARC_V8Plus`, and hard-float versus soft-float version identifiers based on current target flags. `sparc_d_register_target_info` registers a handler for `__traits(getTargetInfo, "floatAbi")`, which returns `"hard"` or `"soft"` depending on `TARGET_FPU`.

## Dependencies
It depends on the D front-end target API and on SPARC target feature macros such as `TARGET_64BIT`, `TARGET_V8PLUS`, and `TARGET_FPU`.

## Integration Points
`sparc-d.h` binds these functions into the D front-end hook table, making them the SPARC-language-specific complement to the general backend configuration.

## Risks
The logic is simple but user-visible. Any mismatch between reported float ABI or version identifiers and the actual code-generation mode would break conditional compilation or runtime assumptions in D code.

## Test/Build Signals
D front-end tests for version identifiers and `getTargetInfo("floatAbi")` on SPARC targets are the primary signals, along with clean compilation of the hook bindings.

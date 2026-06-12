# Research: sources/gcc/gcc/config/loongarch/loongarch-d.cc

## Purpose
This file supplies LoongArch target hooks for the GCC D frontend. It publishes target version identifiers that D code can test with `version (...)` and provides target-info handlers for `__traits(getTargetInfo, ...)`.

## Important APIs/data structures
- `loongarch_d_target_versions()`: `TARGET_D_CPU_VERSIONS` implementation.
- `loongarch_d_register_target_info()`: `TARGET_D_REGISTER_CPU_TARGET_INFO` implementation.
- `loongarch_d_handle_target_float_abi()`: helper that returns the D frontend’s string literal for the active float ABI.
- `d_target_info_spec handlers[]`: local static table mapping `"floatAbi"` to the handler function.

## Control flow
`loongarch_d_target_versions()` checks target-global ABI predicates. It emits either `LoongArch64` or `LoongArch32`, then emits hard-float or soft-float version tags when the corresponding ABI predicate is set. `loongarch_d_register_target_info()` constructs a short handler table and registers it with `d_add_target_info_handlers()`. When the D frontend later evaluates `__traits(getTargetInfo, "floatAbi")`, the registered callback `loongarch_d_handle_target_float_abi()` returns `"hard"`, `"soft"`, or an empty string depending on the ABI state.

## Dependencies
- D frontend target interfaces from `d/d-target.h` and `d/d-target-def.h`.
- LoongArch target ABI predicates exposed via `tm_d.h`.
- GCC tree construction helpers for creating string literals.

## Integration points
- Wires the LoongArch backend into the D frontend’s target-version and target-info extension points.
- Shares the same ABI predicates used by C-family and backend code, so D language feature detection follows the backend configuration.
- Declared via `loongarch-d.h`, which maps these functions onto the frontend hook macros.

## Risks
- Only hard-float and soft-float ABI strings are surfaced; any future intermediate or mixed ABI concept would require updates in both version-tag and trait paths.
- The target-info surface is intentionally minimal. D frontend users may expect more keys than `"floatAbi"` if other architectures expose them.

## Test/build signals
- D frontend tests can validate `version (LoongArch64)` / `version (LoongArch_HardFloat)` behavior and `__traits(getTargetInfo, "floatAbi")`.
- Build failures would likely come from hook signature drift in D frontend headers rather than from local algorithmic complexity.

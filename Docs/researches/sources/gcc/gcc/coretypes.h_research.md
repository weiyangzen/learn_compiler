# Research: sources/gcc/gcc/coretypes.h

## Purpose

`coretypes.h` is a foundational forward-declaration and common-type header for GCC. It centralizes the core pointer aliases, forward declarations, small enums, and lightweight utility type definitions that many compiler subsystems need before full structural definitions are available.

## Important APIs and Data Structures

- Core aliases and forward declarations: `tree`, `rtx`, `gimple_seq`, `basic_block`, `edge`, `bitmap`, `sbitmap`, `cgraph_node`, `varpool_node`, and many specific GIMPLE node structs.
- Coverage-related scalar typedefs: `gcov_type` and `gcov_type_unsigned`, which are later consumed by coverage/profile code.
- Shared enums that encode cross-cutting policy:
  - `ir_type` for major IR families.
  - `tls_model`, `trampoline_impl`, `offload_abi`.
  - `profile_update` and `profile_reproducibility`.
  - `stack_protector`, `unwind_info_type`, `node_frequency`, `optimization_type`, `pad_direction`, `var_init_status`, `warn_strict_overflow_code`.
  - `function_class`, `symbol_visibility`, `flt_eval_method`, `excess_precision_type`, `optimize_size_level`.
- Utility typedefs and templates: `tree_pair`, `string_int_pair`, `kv_pair`, `bitmap_view`, and `gt_pointer_operator`.
- Conditional placeholder definitions in the `USED_FOR_TARGET` branch prevent host-only pointer types from being used incorrectly in target-only build contexts.

## Control Flow

As a header, `coretypes.h` has preprocessor-driven rather than runtime control flow. The main split is between normal host builds and `USED_FOR_TARGET` contexts. In the normal branch, it provides real forward declarations and then includes additional machine-mode and utility headers near the end. In the `USED_FOR_TARGET` branch, it replaces key types like `tree` and `rtx` with intentionally unusable placeholders to stop accidental host-side API use while building target fragments.

There is also a secondary `GENERATOR_FILE` split that changes memory-allocation macros and suppresses some host-only includes. This lets the same central type header participate in generator programs, target code, and normal compiler code without requiring each client to reproduce the same ifdef matrix.

## Dependencies

- Assumes standard integer typedefs are already available for `int64_t` and `uint64_t`.
- Pulls in mode and wide-int related headers at the bottom for non-target-only consumers.
- Uses GCC-specific conventions such as `GTY`, `poly_int`, `memory_block_pool`, and numerous forward declarations that are completed in other headers.

## Integration Points

- This file is the glue layer that lets most GCC headers mention shared types in declarations without forcing the full dependency graph.
- `convert.cc`, `coverage.cc`, and `coroutine-passes.cc` all include it early, which matches its role as a prerequisite for tree, CFG, profile, and pass interfaces.
- The `gcov_type` typedefs tie the generic type universe to the profiling/coverage subsystem.
- The `USED_FOR_TARGET` and `GENERATOR_FILE` branches make it an integration boundary between host compiler code, generated tools, and target-support code.

## Risks

- Because it is so central, even small declaration changes can trigger widespread rebuilds or subtle ODR/include-order failures.
- Forward declarations must remain synchronized with the real definitions elsewhere; stale declarations would cause mismatched assumptions or compile errors.
- The placeholder-type trick in `USED_FOR_TARGET` is defensive but brittle: code that accidentally depends on fuller semantics in that context will fail abruptly.
- Large enum sets in a shared header create ABI-like coupling inside the compiler. Reordering or changing meaning has wide downstream impact.

## Test/Build Signals

- Validation is primarily build-based: nearly every GCC translation unit depends on this file either directly or indirectly.
- The conditional branches for `USED_FOR_TARGET` and `GENERATOR_FILE` mean cross-configuration builds are especially important signals.
- The presence of shared profile and optimization enums suggests regressions here would surface quickly in both middle-end code and target hooks during full compiler builds.

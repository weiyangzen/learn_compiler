# Research: sources/gcc/gcc/config/loongarch/loongarch-target-attr.cc

## Purpose

This file implements LoongArch-specific parsing and validation for `target`, `target_version`, and `target_clones` attributes. It translates attribute strings into mutations of GCC's target option state, supports per-function target overrides, and computes feature masks plus ordering priorities for function multiversioning (FMV).

## Important APIs and Data Structures

- `enum loongarch_attr_opt_type` distinguishes three attribute behaviors: bitmask mutation, enum assignment, and boolean feature toggling.
- `enum features_prio` defines backend-specific FMV priority ordering. The file documents the intended ranking, with LASX above `la64v1.1`, which is above LSX.
- `struct loongarch_attribute_info` describes one supported attribute: textual name, option mask, behavior type, `opt_code`, negation support, FMV feature mask, associated architecture version, and default priority.
- `loongarch_attributes[]` is the authoritative table of supported attributes. It includes handwritten entries for `strict-align`, `cmodel`, `arch`, `tune`, `lsx`, `lasx`, and generated ISA-evolution entries from `loongarch-evol-attr.def`.
- `loongarch_handle_option(...)` applies enum and mask-backed attribute changes to `gcc_options`.
- `loongarch_process_one_target_attr(...)` parses a single attribute token, including `no-` negation and `name=value` forms, and mutates global option state.
- `loongarch_process_target_attr(...)` recursively handles tree lists and comma-separated strings for `target("...")`.
- `loongarch_option_valid_attribute_p(...)` integrates with GCC's attribute validation hook, layering function-specific target options on top of existing state and then invoking `loongarch_option_override_internal`.
- `loongarch_parse_fmv_features(...)` parses FMV feature strings into a `loongarch_fmv_feature_mask` plus one or two priority numbers.
- `loongarch_compare_version_priority(...)` compares versioned decls using the parsed priority vectors from `get_feature_mask_for_version(...)`.

## Control Flow

1. Attribute support is table-driven through `loongarch_attributes[]`, which maps names to parser behavior and FMV metadata.
2. `loongarch_process_one_target_attr` copies and normalizes one token, strips an optional `no-` prefix, splits optional `name=value`, looks up the attribute entry, validates whether negation or arguments are allowed, then dispatches by attribute kind.
3. Mask attributes call `loongarch_handle_option`; enum attributes convert string values with `opt_enum_arg_to_value`; boolean attributes synthesize `cl_decoded_option` state and then special-case LSX/LASX or update ISA evolution masks.
4. `loongarch_process_target_attr` handles nested `TREE_LIST` structures, verifies string arguments, tokenizes comma-separated attribute lists, detects malformed empty fields, and applies each token in sequence.
5. `loongarch_option_valid_attribute_p` snapshots current optimization/target state, restores any existing function-specific state, applies new target attributes, runs target override logic to rebuild derived state, stores the new target option node on the function, and finally restores the global compiler state.
6. For FMV, `loongarch_parse_fmv_features` first splits the string on `;`, handles the special `default` case, optionally parses an explicit `priority=<num>`, then either expands `arch=` into a cumulative feature mask or matches a single feature name from `loongarch_attributes[]`.
7. `loongarch_compare_version_priority` compares max priority first and falls back to the computed feature priority when explicit priorities tie.

## Dependencies

- GCC internal headers: `config.h`, `system.h`, `coretypes.h`, `target.h`, `tree.h`, `tm_p.h`, `diagnostic.h`, `opts.h`.
- GCC option machinery types and helpers such as `gcc_options`, `cl_decoded_option`, `opt_enum_arg_to_value`, `generate_option`, `build_target_option_node`, `build_optimization_node`, `cl_target_option_save`, and `cl_target_option_restore`.
- LoongArch target state and enums are accessed through globals like `la_opt_simd` and option fields in `global_options`.
- Generated attribute-extension content comes from `loongarch-evol-attr.def`.

## Integration Points

- Implements the LoongArch side of GCC's `TARGET_OPTION_VALID_ATTRIBUTE_P` hook for per-function `__attribute__((target(...)))`.
- Feeds GCC's function multiversioning machinery through `loongarch_parse_fmv_features` and `loongarch_compare_version_priority`.
- Relies on `loongarch_option_override_internal` to recompute all derived target state after attribute-driven mutations.
- Shares option semantics with command-line handling by reusing GCC option decoding helpers instead of inventing a separate attribute parser model.

## Risks

- The file mutates `global_options` while parsing attributes, then restores prior state. That pattern is standard for GCC target attributes but is easy to break if any early-exit path forgets to preserve invariants.
- LSX/LASX handling is special-cased rather than entirely table-driven because the two options interact; extending SIMD policy could require touching multiple branches and priority definitions.
- FMV parsing accepts a small custom grammar using `;`, `,`, `=`, and optional `no-`. Error handling is explicit but fragile to ambiguous string forms and depends on exact tokenization order.
- Feature priority is semantic, not just syntactic. Incorrect priority values would not necessarily fail compilation but could silently choose the wrong versioned function at runtime dispatch boundaries.
- Generated evolution-attribute entries mean reviewers must reason about both this file and `loongarch-evol-attr.def` to understand the full supported attribute surface.

## Test and Build Signals

- The file emits detailed `error_at` and `warning_at` diagnostics for malformed attributes, unsupported FMV features, illegal negation, and bad priority syntax; those diagnostics are strong behavioral signals for tests.
- `gcc_unreachable` is used in dispatch defaults, so inconsistent option-table definitions surface as internal compiler failures during development.
- Successful per-function target attribute handling depends on correct construction of `DECL_FUNCTION_SPECIFIC_TARGET` and optional optimization nodes, which is a clear integration signal for attribute tests.
- FMV support is explicitly tested by the presence of `default`, `arch=...`, explicit `priority=...`, and generated feature-entry parsing paths; backend tests exercising `target_version` / `target_clones` are the likely validation mechanism.

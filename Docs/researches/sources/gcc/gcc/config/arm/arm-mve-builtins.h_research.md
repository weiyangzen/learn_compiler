# Research: sources/gcc/gcc/config/arm/arm-mve-builtins.h

## Purpose
This header defines the abstraction model for Arm MVE builtins in GCC. It explains how MVE intrinsic names are decomposed, declares the metadata types used to represent builtin families and individual instances, and defines the class interfaces for registration, overload resolution, semantic checking, folding, and RTL expansion.

## Important APIs/Data Structures
- Naming/model enums:
  - `vector_type_index`
  - `units_index`
  - `predication_index`
  - `type_class_index`
  - `mode_suffix_index`
  - `type_suffix_index`
- Descriptor structs:
  - `mode_suffix_info`
  - `type_suffix_info`
  - `function_group_info`
- Core value type:
  - `function_instance`, which captures `base_name`, `function_base`, `function_shape`, mode suffix, up to two type suffixes, and predication.
- Lifecycle classes:
  - `function_builder`
  - `function_call_info`
  - `function_resolver`
  - `function_checker`
  - `gimple_folder`
  - `function_expander`
- Behavioral interfaces:
  - `function_base`: lowering/folding behavior for a builtin base name.
  - `function_shape`: language-level signature and overload behavior.
- Shared metadata and helper APIs:
  - `type_suffixes[]`
  - `mode_suffixes[]`
  - `scalar_types[]`
  - `acle_vector_types[][]`
  - `get_mve_pred16_t()`
  - `find_mode_suffix(...)`
  - `find_type_suffix(...)`

## Control Flow
- The header itself contains mostly declarations and inline helpers, but it also encodes the intended lifecycle:
  - `function_group_info` supplies static metadata for a builtin family.
  - `function_builder` expands that metadata into unique and overloaded builtin decls.
  - `function_resolver` maps overloaded frontend calls to a unique `function_instance`.
  - `function_checker` validates semantic constraints after resolution.
  - `gimple_folder` optionally folds calls before RTL.
  - `function_expander` lowers the call by delegating to `function_base::expand`.
- Inline methods on `function_instance` provide the common data projections used across all stages: type lookup, tuple arity lookup, mode lookup, and memory-type lookup.

## Dependencies
- Depends on the MVE metadata inventory in `arm-mve-builtins.def`.
- Uses GCC internal types such as `tree`, `machine_mode`, `location_t`, `gcall`, `rtx`, and GC annotations like `GTY`.
- Assumes the existence of global type tables populated by implementation code, especially `scalar_types` and `acle_vector_types`.

## Integration Points
- Included by `arm-mve-builtins.cc` to provide the class and enum contracts that the implementation fills in.
- Shapes declared separately in `arm-mve-builtins-shapes.h` implement the `function_shape` interface defined here.
- Function-base implementations from the MVE builtin base layer plug into the `function_base` interface declared here.
- The ARM backend exposes public hooks in `arm-protos.h` that return to the concrete implementations of the APIs declared by this header.

## Risks
- The design is intentionally split between `function_base` and `function_shape`; confusing those responsibilities would create hard-to-debug overload or lowering bugs.
- Enum ordering is significant because tables indexed by these enums are generated from the `.def` file.
- `function_instance` uses exactly two type suffix slots. New builtin patterns that need more than two independently varying type axes would require model changes, not just metadata edits.
- The inline helper layer assumes that global type tables have already been initialized; using these accessors too early would produce invalid lookups.

## Test/Build Signals
- Extensive commentary at the top of the file is a design signal: the abstraction boundaries are part of the implementation contract, not just documentation.
- Header guard `GCC_ARM_MVE_BUILTINS_H` protects inclusion.
- The inline defaults in `function_base::call_properties` and helpers like `find_type_suffix` embed invariants that are later reinforced by `gcc_unreachable` in the implementation.
- Successful multi-pass inclusion of `arm-mve-builtins.def` here is a build signal that the metadata schema and the enum/table consumers remain aligned.

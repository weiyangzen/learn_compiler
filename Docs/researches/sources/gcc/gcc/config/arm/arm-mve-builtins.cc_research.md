# Research: sources/gcc/gcc/config/arm/arm-mve-builtins.cc

## Purpose
This is the implementation core for Arm MVE ACLE builtins in GCC. It registers MVE vector and tuple types, materializes builtin function declarations from metadata tables, resolves overloaded calls, performs semantic checks, folds supported calls at GIMPLE level, and expands calls into RTL.

## Important APIs/Data Structures
- `vector_type_info`: maps each ACLE vector/predicate type to its user-facing name and whether it needs floating-point ABI support.
- `registered_function`: stores a `function_instance`, its `FUNCTION_DECL`, ABI requirement flag, and whether the decl is an overload placeholder.
- Global registries:
  - `vector_types[]`, `pred_suffixes[]`, `mode_suffixes[]`, `type_suffixes[]`
  - `abi_vector_types[]` and `acle_vector_types[][]`
  - `registered_functions` and `function_table`
- Type-registration helpers:
  - `register_builtin_types`
  - `register_vector_type`
  - `register_builtin_tuple_types`
- Frontend pragma entrypoints:
  - `handle_arm_mve_types_h()`
  - `handle_arm_mve_h(bool preserve_user_namespace)`
- Builtin lifecycle classes:
  - `function_builder`
  - `function_resolver`
  - `function_checker`
  - `gimple_folder`
  - `function_expander`
- Public target hooks exported from this file:
  - `builtin_decl`
  - `resolve_overloaded_builtin`
  - `check_builtin_call`
  - `gimple_fold_builtin`
  - `expand_builtin`

## Control Flow
- Startup for types:
  - `handle_arm_mve_types_h()` rejects duplicate inclusion, checks `TARGET_HAVE_MVE`, builds ABI vector types from `arm_simd_types`, registers ACLE names, and synthesizes tuple wrapper types with a mandated `val` field.
- Startup for builtins:
  - `handle_arm_mve_h()` requires prior type registration, allocates `function_table`, constructs a `function_builder`, and iterates `function_groups` to register every builtin form.
- Declaration generation:
  - `function_builder` constructs full names and overloaded aliases from base name, mode suffix, type suffixes, and predication suffix.
  - It creates both prefixed and optionally unprefixed declarations, and also emits placeholder decls to keep builtin numbering stable across C/C++ and LTO.
- Overload resolution:
  - `resolve_overloaded_builtin()` dispatches to `function_resolver` when a registered decl is marked overloaded.
  - `function_resolver` infers vector, tuple, pointer, and scalar types from arguments, checks arity and predicate placement, and maps calls to the unique registered non-overloaded decl.
- Semantic checking:
  - `check_builtin_call()` validates extension requirements and runs `function_checker`.
  - `function_checker` enforces integer-constant-expression requirements, enum membership, ranges, and stride constraints before handing off to shape-specific checks.
- Optimization and lowering:
  - `gimple_fold_builtin()` routes to `gimple_folder`, which only folds when MVE is enabled and the result location is usable.
  - `expand_builtin()` validates floating-point requirements and uses `function_expander` to lower the call into RTL operands and instructions.
  - `function_expander` handles plain, predicated, load/store, and optab-based expansions, including predicate mode coercion and fallback-lane selection for `_m`, `_x`, and `_z` behavior.

## Dependencies
- Pulls in a large amount of GCC backend infrastructure: trees, RTL, GIMPLE, optabs, insn descriptions, diagnostics, language hooks, and target machinery.
- Uses local ARM headers:
  - `arm-protos.h`
  - `arm-builtins.h`
  - `arm-mve-builtins.h`
  - `arm-mve-builtins-base.h`
  - `arm-mve-builtins-shapes.h`
- Uses metadata from `arm-mve-builtins.def` and, transitively, `arm-mve-builtins-base.def`.
- Depends on global type catalogs such as `arm_simd_types` to map scalar element types to 128-bit ABI vector types.

## Integration Points
- Frontend pragmas `#pragma GCC arm "arm_mve_types.h"` and `#pragma GCC arm "arm_mve.h"` enter here through `handle_arm_mve_types_h` and `handle_arm_mve_h`.
- The rest of the ARM backend reaches this file through the `arm_mve` namespace hooks declared in `arm-protos.h`.
- Registered function codes are encoded with `ARM_BUILTIN_MVE`, so they integrate with the broader ARM builtin dispatch path.
- The generated vector and tuple types become language-visible ACLE types used by overload matching and diagnostics.
- Expansion relies on instruction patterns and predicates defined elsewhere in the backend; this file is the glue from ACLE source syntax to those lower-level patterns.

## Risks
- Registration order is fragile by design: `arm_mve.h` handling fails unless `arm_mve_types.h` handling happened first.
- The placeholder-decl scheme is necessary for stable builtin numbering; changing it can break C/C++ consistency and LTO streaming assumptions.
- Overload resolution is manual and highly rule-based. Incorrect shape metadata or type inference rules can silently select the wrong builtin form or degrade diagnostics.
- Predicate handling is subtle. `add_input_operand` rewrites constant predicates for packed predicate modes, and mistakes there can cause ICEs or lane mismatches.
- Floating-point gating is split across registration metadata and runtime checks via `check_requires_float`; inconsistency would expose unsupported interfaces or suppress valid ones.
- Tuple-type synthesis assumes vector-layout invariants and 64-bit alignment; backend type-model changes could invalidate those assertions.

## Test/Build Signals
- Dense use of `gcc_assert` and `gcc_unreachable` signals invariants that are expected to hold during compiler execution.
- User-facing errors for duplicate definitions, missing MVE enablement, wrong include order, and invalid argument forms provide direct behavioral signals.
- `function_builder::get_attributes` attaches `const`, `pure`, `nothrow`, and `leaf` based on computed call properties, which is a signal that this file participates in optimization metadata as well as lowering.
- The file is table-driven: successful compilation depends on the `arm-mve-builtins.def` macro expansions staying structurally consistent with the class logic here.

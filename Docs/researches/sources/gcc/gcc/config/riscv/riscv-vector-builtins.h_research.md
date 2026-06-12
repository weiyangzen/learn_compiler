# Research: sources/gcc/gcc/config/riscv/riscv-vector-builtins.h

## Purpose

This header is the central metadata and dispatch framework for GCC’s RISC-V vector intrinsics. It explains how intrinsic names are assembled, defines the enums and type descriptors that model every RVV builtin instance, and declares the class interfaces used to register functions, resolve overloads, validate calls, fold gimple, and expand RTL.

## Important APIs/data structures

- Extension gating:
  `required_ext`, `rvv_builtin_partition`, `required_ext_to_isa_name`, and `required_extensions_specified` map builtin groups to ISA feature checks such as `TARGET_VECTOR`, `TARGET_ZVBB`, `TARGET_XTHEADVECTOR`, and vendor subextensions.
- Type and suffix enums:
  `operand_type_index`, `vector_type_index`, `predication_type_index`, and `rvv_base_type` are generated from `riscv-vector-builtins.def` and act as stable indexes into the builtin metadata tables.
- Type tables:
  `rvv_builtin_types_t`, `rvv_builtin_suffixes`, `function_type_info`, `rvv_type_info`, and `rvv_op_info` describe concrete tree types, string suffixes, required extensions, operand families, and ret/arg type categories.
- Type translation helper:
  `rvv_arg_type_info` exposes `get_scalar_type`, `get_vector_type`, `get_tree_type`, pointer-type builders, tuple-subpart resolution, and reinterpretation helpers that derive concrete `tree` nodes from logical base types.
- Function descriptors:
  `function_group_info` models a family of related intrinsics; `function_instance` models one concrete intrinsic instance with a base, shape, type, predication policy, and operand descriptor.
- Registration and lowering classes:
  `function_builder`, `function_call_info`, `gimple_folder`, `function_expander`, `function_base`, `function_checker`, and `function_shape` define the registration, overload, semantic-check, gimple-fold, and RTL-expansion pipeline.

## Control flow

The header documents and encodes a staged pipeline:

- `function_group_info` provides a static description of an intrinsic family: base name, behavior object, shape object, operand alternatives, predication alternatives, and required extension.
- `function_builder::register_function_group` expands that family into individual `function_instance` objects, allocates concrete GCC `tree` argument types, applies predication operands, constructs names, and registers builtin decls.
- Front-end overload resolution uses `function_shape` and `function_checker` to determine the matching `function_instance` and reject semantically invalid constant arguments.
- Mid-end simplification uses `gimple_folder::fold` through `function_base::fold` for target-specific constant folding opportunities.
- Back-end lowering uses `function_expander`, whose helpers build operand arrays and call `function_base::expand` to emit the final RTL instruction pattern.

Several inline helpers make the runtime path cheaper: `function_expander::expand`, operand insertion helpers, type queries on `rvv_arg_type_info`, and default behavior on `function_base`.

## Dependencies

- Pulls its core type inventory from `riscv-vector-builtins.def`.
- Depends on GCC internal types and conventions such as `tree`, `gimple`, `gcall`, `gimple_stmt_iterator`, `rtx`, `machine_mode`, `insn_code`, `obstack`, and GTY annotations.
- Uses backend target macros such as `TARGET_VECTOR`, `TARGET_ZVBB`, `TARGET_ZVKNED`, `TARGET_XANDESVDOT`, and similar feature toggles.
- Assumes the existence of backend helpers like `CONSTM1_RTX`, `gen_scalar_move_mask`, and vector-mode/type builders defined elsewhere in the RISC-V backend.

## Integration points

- Serves as the shared contract between intrinsic declaration/registration code and the lowering/validation code for RVV builtins.
- Couples directly to the type, operand, predication, and rounding inventories defined in `riscv-vector-builtins.def`.
- Encodes builtin partition bits that feed function-code numbering and therefore interact with GCC’s builtin dispatch tables.
- Provides the APIs that function-base implementations use to express instruction semantics and side effects through `call_properties`, predication policies, and `expand`.

## Risks

- This header is structurally central. Small enum, table, or helper changes can cascade into name mangling, overload resolution, semantic checking, or RTL expansion failures.
- The generated enum indexes must stay aligned with all metadata arrays; any drift becomes a latent miscompile risk rather than a simple compile error.
- `required_ext` is manually synchronized with both the ISA-name mapper and the feature predicate switch. Missing updates will misreport diagnostics or incorrectly enable/disable intrinsics.
- Default behavior in `function_base` is conservative, but wrong overrides can under-model side effects such as CSR access, trapping, or memory operations.

## Test/build signals

- Compile-time failures usually appear as missing enum values, array bound mismatches, unresolved helper references, or GTY/type issues.
- Front-end RVV intrinsic tests should exercise overloaded and non-overloaded names, predicated variants, and constant-argument diagnostics.
- Runtime or assembly tests should confirm that lowering selects the expected instruction form, mask behavior, VL handling, and rounding-mode operands.
- Feature-gating tests across `-march` variants are important because `required_extensions_specified` is the first line of availability control.

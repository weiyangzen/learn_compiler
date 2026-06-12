# Research: sources/gcc/gcc/config/aarch64/aarch64-sve-builtins.cc

## Purpose
This translation unit is the central implementation of GCC's AArch64 SVE builtin system. It converts declarative inventories from the `.def` files into registered builtin types and functions, resolves overloaded ACLE calls, performs semantic checks, folds eligible calls in GIMPLE, and expands the remaining calls into RTL/instruction patterns.

## Important APIs/Data Structures
- `vector_type_info` records ACLE name, ABI name, and mangled name for each scalar-vector or predicate type generated from [aarch64-sve-builtins.def](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/config/aarch64/aarch64-sve-builtins.def).
- `registered_function` stores a `function_instance`, the created `tree decl`, required extension metadata, and an `overloaded_p` flag.
- `registered_function_hasher` and `function_table` provide hash lookup from a `function_instance` to the registered decl, which is used for overload resolution and call redirection.
- `mode_suffixes[]`, `type_suffixes[]`, `group_suffixes[]`, `types_*[]`, `groups_*[]`, and `preds_*[]` form the static metadata tables that expand the macro DSL into concrete combinations.
- `function_group_info function_groups[]` is the compiled inventory of arm_sve.h functions; it is built by including the master `.def` file with `DEF_SVE_FUNCTION_GS_FPM` redefined.
- `function_builder` synthesizes names, attributes, and builtin decls, and registers direct or overloaded forms.
- `function_resolver` performs manual overload resolution and type inference for builtin calls that share a short overloaded name.
- `function_checker` validates semantic restrictions such as immediate operands and feature availability.
- `gimple_folder` performs call rewrites and fold-time canonicalization, including redirecting all-true `_m`/`_z` forms to `_x`/unpredicated forms when possible.
- `function_expander` lowers calls to RTL by selecting exact/predicated load-store/optab-based instruction sequences and handling side conditions such as FPM setup.
- Global type registries such as `scalar_types`, `abi_vector_types`, `acle_vector_types`, `acle_svpattern`, and `acle_svprfop` define the frontend-visible builtin type universe.

## Control Flow
The file implements the full lifecycle of SVE builtins.

1. Static table construction:
   Macro inclusion of [aarch64-sve-builtins.def](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/config/aarch64/aarch64-sve-builtins.def) builds vector/type/group suffix tables and the `function_groups[]` inventory. Because that master file includes [aarch64-sve-builtins-sve2.def](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/config/aarch64/aarch64-sve-builtins-sve2.def), SVE2 declarations flow into the same table.

2. Compiler startup:
   `init_builtins()` switches to an SVE-capable target context, calls `register_builtin_types()`, and in LTO mode pre-registers arm_sve/arm_sme/bridge headers so builtin numbering stays stable.

3. Type registration:
   `register_builtin_types()` constructs ABI vector or predicate types, marks them sizeless, attaches `"SVE type"` metadata, and registers `__SV...` names. `handle_arm_sve_h()` then registers ACLE names like `svint32_t`, tuple wrapper types, and enums `svpattern`/`svprfop`.

4. Function registration:
   `handle_arm_sve_h()` creates `function_table`, constructs a `function_builder`, and iterates `function_groups[]`. For each group, `function_builder::register_function_group()` calls the shape's `build()` method, which enumerates allowed suffix/group/predication combinations and calls back into `add_unique_function()` and `add_overloaded_function()`.

5. Frontend resolution and checking:
   `resolve_overloaded_builtin()` maps a short overloaded decl to a specific non-overloaded decl through `function_resolver`. `check_builtin_call()` enforces architectural extension requirements and per-shape argument rules.

6. Middle-end folding:
   `gimple_fold_builtin()` constructs a `gimple_folder`, which can redirect calls to equivalent decls or simplify address/predicate handling before expansion.

7. RTL expansion:
   `expand_builtin()` rechecks required extensions and dispatches to `function_expander::expand()`. The expander materializes arguments, optionally writes FPMR for `_fpm` forms, and asks the referenced `function_base` to emit the instruction sequence.

## Dependencies
- Includes a large set of GCC frontend, middle-end, and RTL headers such as `tree.h`, `gimple.h`, `expr.h`, `emit-rtl.h`, `insn-codes.h`, and `optabs.h`.
- Depends on local SVE support headers:
  [aarch64-sve-builtins.h](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/config/aarch64/aarch64-sve-builtins.h),
  [aarch64-sve-builtins-base.h](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/config/aarch64/aarch64-sve-builtins-base.h),
  [aarch64-sve-builtins-sve2.h](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/config/aarch64/aarch64-sve-builtins-sve2.h),
  [aarch64-sve-builtins-sme.h](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/config/aarch64/aarch64-sve-builtins-sme.h),
  and shape definitions in `aarch64-sve-builtins-shapes.h`.
- Uses macro-expanded data from [aarch64-sve-builtins.def](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/config/aarch64/aarch64-sve-builtins.def), which itself pulls in the SVE2 inventory.
- Integrates with AArch64 target feature logic, builtin code numbering (`AARCH64_BUILTIN_SVE`), and pragma handlers for `arm_sve.h`, `arm_sme.h`, and `arm_neon_sve_bridge.h`.

## Integration Points
- Exposes the backend hooks `init_builtins`, `builtin_decl`, `resolve_overloaded_builtin`, `check_builtin_call`, `gimple_fold_builtin`, `expand_builtin`, `mangle_builtin_type`, and `builtin_type_p`.
- Implements the `#pragma GCC aarch64 "arm_sve.h"` and related registration flows that make ACLE types and functions visible to the frontend.
- Bridges declarative builtin lists to target-specific expansion through `function_base`/shape objects.
- Shares numbering and placeholder behavior across C, C++, and LTO to keep builtin identities stable.
- Supplies type metadata used by mangling and ABI recognition, including tuple wrappers and sizeless type attributes.

## Risks
- This file is a dense macro-driven dispatcher with several layers of indirection. A local change can affect registration, overload resolution, folding, and expansion simultaneously.
- Builtin numbering and placeholder generation are sensitive because C, C++, and LTO must agree. Reordering or conditional registration bugs can break cross-language/LTO correctness.
- Many invariants are assertion-based, especially around vector modes, tuple layouts, and result modes. Violations may surface only under specific extension/type combinations.
- Feature gating is split between registration metadata and runtime call checks. If these drift, users may see incorrectly exposed APIs or late diagnostics.
- The overloading machinery depends on exact type matching for sizeless/vector/tuple types. Small type-identity changes can destabilize overload selection or diagnostics.
- Folding optimizations such as redirecting predicated calls rely on constant-predicate recognition; mistakes there could silently change semantics.

## Test/Build Signals
- Build signals include successful macro expansion of all `.def` inventories, correct compilation of the registration tables, and link resolution for all referenced `function_base` objects.
- Frontend smoke coverage comes from parsing `arm_sve.h`, defining all `sv*_t`/tuple types, and accepting valid builtin calls while rejecting invalid ones with targeted diagnostics.
- Overload-resolution coverage comes from calls to overloaded ACLE names across mixed scalar, vector, tuple, pointer, and predicate argument patterns.
- Middle-end coverage comes from `gimple_fold_builtin()` transformations, especially predicate redirection and contiguous load/store address adjustments.
- Backend coverage comes from `expand_builtin()` successfully selecting insn patterns and respecting feature checks; failures appear as missing optabs, bad predicates, assertion failures, or incorrect codegen.

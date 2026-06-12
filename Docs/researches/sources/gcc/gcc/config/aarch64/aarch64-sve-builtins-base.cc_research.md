# Research: sources/gcc/gcc/config/aarch64/aarch64-sve-builtins-base.cc

## Purpose
This file is the primary implementation unit for AArch64 SVE ACLE builtin semantics in the local subset. It defines helper routines, many `function_base` subclasses, and the final static object bindings that connect symbolic builtin names such as `svadd`, `svld1`, and `svwhilelt` to concrete folding and RTL expansion behavior. In practice, it is the translation layer between abstract builtin descriptions and GCC middle-end / back-end code generation.

## Important APIs/data structures
- `function_base` subclasses such as `svabd_impl`, `svcmp_impl`, `svld1_impl`, `svwhilelx_impl`, and many others provide per-builtin overrides of `fold`, `expand`, and occasionally `call_properties`.
- `function_expander &e` is the core expansion context. The implementations use methods such as `map_to_rtx_codes`, `map_to_unspecs`, `use_exact_insn`, `use_cond_insn`, `use_pred_x_insn`, `rotate_inputs_left`, `add_ptrue_hint`, `tuple_mode`, and `vector_mode`.
- `gimple_folder &f` is the constant-folding context. `fold` methods inspect `gimple_call_arg`, build simplified trees, and sometimes emit replacement GIMPLE assignments or predicate constants.
- Local helpers `is_undef`, `unspec_cmla`, `unspec_fcmla`, and `unspec_cond_fcmla` centralize recurring analysis and UNSPEC selection.
- The `FUNCTION` and `NEON_SVE_BRIDGE_FUNCTION` macros at the end of the file instantiate static objects and publish `const function_base *const` registry entries into `aarch64_sve::functions` and `aarch64_sve::neon_sve_bridge_functions`.

## Control flow
- Expansion starts from the global registry objects declared at file end, e.g. `FUNCTION (svadd, rtx_code_function, ...)`.
- Each builtin name is associated with a concrete implementation class instance. Calls routed through that instance dispatch into virtual `expand` and optionally `fold` methods.
- `fold` methods short-circuit obvious cases first. Common patterns include returning `pfalse`-derived constants, collapsing all-false predicates, converting comparisons into native GIMPLE expressions, or building compile-time permutation results.
- `expand` methods then map the normalized builtin call to an RTL pattern. Many implementations choose among:
  - generic `rtx_code` mapping for arithmetic/logical operations,
  - `UNSPEC`-based instruction selection for SVE-specific semantics,
  - exact named insn codes for irregular instructions,
  - operand reordering to match GCC optab or machine description operand conventions,
  - predication-specific paths for `PRED_x`, `_m`, `_z`, implicit, and unpredicated forms.
- The file ends by binding every supported builtin base name to one implementation object, making the registry consumable by the surrounding builtin framework.

## Dependencies
- Includes broad GCC middle-end and RTL headers such as `tree.h`, `rtl.h`, `optabs.h`, `gimple*.h`, `emit-rtl.h`, `ssa.h`, and `tree-ssa.h`, showing that both compile-time folding and low-level expansion happen here.
- Depends directly on local SVE infrastructure headers:
  - `aarch64-sve-builtins.h`
  - `aarch64-sve-builtins-shapes.h`
  - `aarch64-sve-builtins-base.h`
  - `aarch64-sve-builtins-functions.h`
- Uses numerous target hooks and code selectors such as `code_for_aarch64_pred_*`, `code_for_aarch64_sve*`, `direct_optab_handler`, `targetm.array_mode`, and target-specific UNSPEC enumerators.
- The implementation assumes the presence of `function_instance`, suffix metadata, predication enums, and helper predicates like `is_pfalse`, `integer_all_onesp`, and `lookup_fndecl`, which are defined outside this file.

## Integration points
- Integrates upward with the builtin declaration/registration pipeline via the exported `aarch64_sve::functions::*` pointers. Other components can look up a builtin base symbol and obtain its fold/expand policy.
- Integrates sideways with [`aarch64-sve-builtins-functions.h`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/config/aarch64/aarch64-sve-builtins-functions.h), which provides the reusable implementation base classes and helper macros that many definitions in this file instantiate.
- Integrates with [`aarch64-sve-builtins-base.h`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/config/aarch64/aarch64-sve-builtins-base.h), which exposes the registry symbols declared here to the rest of the target code.
- Integrates conceptually with [`aarch64-sve-builtins-base.def`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/config/aarch64/aarch64-sve-builtins-base.def): the `.def` file enumerates builtin families and shape metadata, while this `.cc` file supplies the actual semantic implementation objects for those names.
- Also publishes the small NEON/SVE bridge registry through `neon_sve_bridge_functions`.

## Risks
- This file is large and highly irregular. The risk of accidental semantic drift is high when modifying shared helpers or a reusable implementation class, because many builtins are bound to a single implementation pattern.
- Operand rotation is pervasive for fused, reversed, lane, and fold-style operations. A subtle off-by-one in `rotate_inputs_left` or merge-argument handling can miscompile multiple intrinsics without obvious syntax breakage.
- Predication handling is split across generic and exact-insn paths. Choosing `use_exact_insn`, `use_cond_insn`, `use_unpred_insn`, or `use_pred_x_insn` incorrectly can change merge/zeroing behavior or exception semantics.
- Folding logic depends on GCC SSA and predicate conventions. The `is_undef` check, `pfalse` simplifications, and compile-time `while` predicate folding can become stale if upstream IR invariants change.
- The end-of-file registry must stay aligned with declarations in `base.h` and with builtin inventory in the `.def` file; mismatches can surface as missing symbols or unreachable builtins.

## Test/build signals
- No standalone tests or build directives are embedded here. Verification is indirect through successful GCC target builds and SVE intrinsic test coverage.
- Strong build signals include:
  - C++ compilation success against many GCC internal headers and target hooks,
  - successful resolution of `CODE_FOR_*`, `code_for_aarch64_*`, and UNSPEC identifiers,
  - link-time consistency between the exported `functions::*` symbols here and declarations in `base.h`.
- Strong behavioral signals would come from GCC tests that exercise constant folding, predication variants, tuple operations, gather/scatter forms, and special instructions like `svwhile*`, `svclast*`, and fused arithmetic intrinsics.

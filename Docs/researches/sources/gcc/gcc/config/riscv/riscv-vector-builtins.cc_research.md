# Research: sources/gcc/gcc/config/riscv/riscv-vector-builtins.cc

## Purpose

This file is the central implementation of GCC's RISC-V Vector intrinsic frontend/backend bridge. It defines RVV builtin vector and tuple types, materializes builtin function declarations from table-driven metadata, resolves overloaded intrinsic calls, validates call semantics, folds eligible calls at GIMPLE time, and lowers builtin calls into RTL expansion helpers for the RISC-V backend. In practice, it is the dispatch layer between declarative RVV intrinsic descriptions in `*.def` files and executable compiler behavior.

## Important APIs and Data Structures

- `vector_type_info`
  Carries the user-facing RVV type name, ABI name, and mangled ABI name for each vector or tuple type emitted from `riscv-vector-builtins.def`.

- `registered_function`
  Stores one registered intrinsic instance: the `function_instance`, generated decl, overload name, cached argument types, overloaded/non-overloaded status, and required ISA extension. It also computes overload hashes for C++-style resolution and non-overloaded alias lookup.

- `function_instance`
  Identifies one concrete intrinsic variant by base operation, shape, selected RVV type, predication flavor, and operand schema (`rvv_op_info`). It exposes hashing, equality, return/argument type lookup, and side-effect classification such as `reads_global_state_p`, `modifies_global_state_p`, and `could_trap_p`.

- Global metadata tables
  The file is dominated by declarative tables built from `riscv-vector-builtins.def`, `riscv-vector-builtins-types.def`, and `*-functions.def`. Key groups are:
  - `vector_types`, `operand_suffixes`, `type_suffixes`, `predication_suffixes`
  - type families such as `i_ops`, `u_ops`, `f_ops`, widening/narrowing families, tuple families, crypto/vendor-specific families
  - argument signatures (`rvv_arg_type_info[]`) and operand recipes (`rvv_op_info`)
  - `function_groups[]`, which links intrinsic names to a `function_base`, `function_shape`, predication set, operand recipe, and required extension

- Type registries
  - `abi_vector_types[NUM_VECTOR_TYPES + 1]`: ABI-level RVV types such as `__rvv_*`
  - `builtin_types[NUM_VECTOR_TYPES + 1]`: frontend-visible scalar/vector/pointer forms used during declaration building and lowering

- Function registries
  - `partition_functions[NUM_RVV_EXT_PARTITIONS]`: per-extension-partition storage for encoded builtin subcodes
  - `function_table`: hash from concrete `function_instance` to `registered_function`
  - `non_overloaded_function_table`: hash from overload name plus argument signature to non-overloaded implementation

- `rvv_switcher`
  RAII helper that temporarily broadens mode/register availability and optionally pollutes ISA/ELEN/ZVL/ZVF flags so builtin type registration can proceed even before normal target mode setup is complete.

- Worker classes
  - `function_builder`: constructs types, names, attributes, and registrations
  - `gimple_folder`: tries to constant-fold or simplify RVV builtin calls through the `function_base`
  - `function_expander`: converts a builtin call into RTL operands and emits the chosen instruction pattern
  - `function_checker`: performs semantic validation such as immediate-argument checks

## Control Flow

- Startup and type registration
  `init_builtins()` is the entry point. In normal compilation it requires `TARGET_VECTOR` and calls `register_builtin_types()`. In LTO it delegates to `handle_pragma_vector()` because pragma-driven registration can reconstruct the necessary declarations.

- Temporary target enablement
  `rvv_switcher` snapshots target flags and `have_regs_of_mode`, optionally forces vector-related capabilities on, marks `riscv_registering_builtins = true`, and restores the previous state on destruction. This is a critical bootstrap step because RVV types need usable machine modes during builtin creation.

- ABI and frontend type construction
  `register_builtin_types_on_null()` expands the `.def` tables and calls:
  - `register_builtin_type()` for ordinary vector types
  - `register_tuple_type()` for tuple/segment types
  The code marks types as artificial, indivisible, sizeless, and tagged with an `"RVV type"` attribute carrying the ABI mangling string. `register_vector_type()` then publishes the `riscv_vector.h` names and populates `builtin_types[type].vector` and pointer forms.

- Function registration
  `handle_pragma_vector()` is the one-shot constructor for the public builtin surface:
  - registers vector/tuple types
  - registers enum types for `__RISCV_VXRM` and `__RISCV_FRM`
  - allocates `function_table`
  - iterates `function_groups[]`
  - lets each `function_shape` call back into `function_builder`

- Naming and declaration synthesis
  `function_builder` composes names from base names plus SEW/NF/type/predication suffixes, builds function types from `rvv_arg_type_info`, injects merge/mask/rounding/vl operands in `apply_predication()`, derives `const`/`pure`/`nothrow`/`leaf` attributes from `function_instance` side-effect flags, and assigns each decl a partitioned builtin code via `add_function()`.

- Extension partitioning
  `get_builtin_partition()` maps each intrinsic to an extension partition. Plain `VECTOR_EXT` functions are split between `RVV_PARTITION_VECTOR` and `RVV_PARTITION_VECTOR_NO_XTHEAD`; the latter captures fractional LMUL cases and operations known to be unsupported by XTheadVector via `is_fractional_lmul()` and `xthvector_unsupported_p()`.

- Overload resolution and call checking
  - `check_builtin_call()` builds a `function_checker` and delegates validation to the `function_shape`
  - `resolve_overloaded_builtin()` takes an overloaded placeholder decl, hashes the actual argument types, and looks up the concrete implementation in `non_overloaded_function_table`
  - the file contains an explicit guard against zero-argument overloaded forms because otherwise registration can succeed but later expansion would ICE

- GIMPLE folding
  `gimple_fold_builtin()` finds the registered instance and asks `gimple_folder::fold()` to delegate to `base->fold(*this)`. Folding is disabled when RVV is not enabled, and also skipped when a non-void call has no destination.

- RTL expansion
  `expand_builtin()` performs final ISA/ELEN validation, builds a `function_expander`, and delegates to `base->expand(*this)`. The expander has helper paths for:
  - exact operand-to-insn mappings
  - contiguous loads/stores
  - fault-only-first loads with optional VL writeback
  - compare instructions
  - ternary/widening operations
  - scalar move/broadcast cases
  It synthesizes mask, merge, tail policy, mask policy, AVL, and FRM operands as required before calling `maybe_expand_insn()`.

## Dependencies

- GCC middle-end and frontend infrastructure
  The file depends on tree/RTL/GIMPLE machinery, diagnostics, mode handling, language hooks, target hooks, and builtin declaration helpers from headers such as `tree.h`, `rtl.h`, `gimple.h`, `expr.h`, `langhooks.h`, `targhooks.h`, and `emit-rtl.h`.

- RISC-V backend metadata and helpers
  It uses RVV-specific declarations from:
  - `riscv-vector-builtins.h`
  - `riscv-vector-builtins-shapes.h`
  - `riscv-vector-builtins-bases.h`
  - vendor extensions in `sifive-vector-builtins-bases.h` and `andes-vector-builtins-bases.h`

- Declarative definition files
  Most type families, suffix tables, enum values, and function groups are generated from:
  - `riscv-vector-builtins.def`
  - `riscv-vector-builtins-types.def`
  - `riscv-vector-builtins-functions.def`
  - `thead-vector-builtins-functions.def`
  - `sifive-vector-builtins-functions.def`
  - `andes-vector-builtins-functions.def`

- Target state and ISA feature queries
  The implementation directly reads and temporarily mutates global target flags such as `riscv_isa_flags`, `riscv_vector_elen_flags`, `riscv_zvl_subext`, and `riscv_zvf_subext`, and it relies on helpers like `required_extensions_specified()` and `required_ext_to_isa_name()`.

## Integration Points

- Target builtin lifecycle
  `init_builtins()`, `builtin_decl()`, `gimple_fold_builtin()`, `expand_builtin()`, `check_builtin_call()`, `resolve_overloaded_builtin()`, and `verify_type_context()` are the visible hooks this file contributes to GCC's target-specific builtin pipeline.

- RISC-V pragma integration
  `handle_pragma_vector()` implements `#pragma riscv intrinsic vector`, making RVV types/functions visible on demand and guarding against duplicate registration.

- ABI and C++ mangling support
  `lookup_vector_type_attribute()`, `mangle_builtin_type()`, and the injected `"RVV type"` attribute connect the created types to ABI naming and overload/mangling behavior.

- Vendor and extension partition behavior
  Builtins are partitioned by base RVV, vector crypto extensions, XTheadVector constraints, SiFive extensions, and Andes extensions. That partitioning drives builtin code encoding and later lookup.

- Backend instruction patterns
  `function_expander` ultimately depends on `insn_code`, `insn_data`, `code_for_pred_fault_load*`, `code_for_pred_strided_broadcast()`, and `maybe_expand_insn()`, so its success is tightly coupled to RISC-V machine description patterns.

## Risks

- Table-driven complexity
  The file's correctness depends on consistency across several `.def` files, operand recipes, type families, and `function_shape`/`function_base` implementations. A metadata mismatch can compile cleanly but break overload resolution or expansion later.

- Bootstrap and global-state mutation
  `rvv_switcher` intentionally mutates global target flags and mode-availability tables during registration. Any lifecycle mistake here can create hard-to-debug cross-phase behavior or frontend/backend inconsistencies.

- Silent type omission
  Several registration paths intentionally skip illegal or unavailable vector types instead of emitting user-friendly diagnostics. That improves robustness but risks opaque downstream failures such as missing types or unmatched overloads.

- Overload hashing fragility
  `registered_function::overloaded_hash()` hashes a reduced type signature based on signedness, mode, pointer/vector-ness, and special handling for VXRM/FRM-sensitive forms. This is compact, but any new overload dimension must be reflected here or collisions/misresolutions become possible.

- Late ISA validation
  Some extension checks are deferred until expansion time. That keeps registration broad, but it means invalid calls can survive further into compilation before producing errors.

- Backend pattern dependence
  Expansion helpers assert exact operand counts and call `maybe_expand_insn()`. Changes in machine descriptions or operand ordering can surface as invalid builtin argument diagnostics or ICE-prone mismatches if not updated in lockstep.

## Test/Build Signals

- Internal correctness guards
  The file uses many `gcc_assert()` and `gcc_unreachable()` checks around mode legality, type layout, partition mapping, and tuple/vector invariants. Those are strong build-time signals for metadata drift.

- Diagnostic paths
  Error reporting is explicit for missing ISA extensions, invalid immediates, disallowed sizeless-type contexts, duplicate pragma registration, unrecognized builtins, and zero-argument overloaded calls. These are the main behavioral signals expected in testsuites.

- Hook-based execution points
  Relevant integration paths for tests are:
  - builtin initialization through `init_builtins()`
  - pragma exposure through `handle_pragma_vector()`
  - semantic checking through `check_builtin_call()`
  - overload resolution through `resolve_overloaded_builtin()`
  - fold-time behavior through `gimple_fold_builtin()`
  - final lowering through `expand_builtin()`

- No standalone tests in file
  This source file contains no self-tests. Confidence depends on GCC target tests that compile RVV intrinsic code under different `-march`/extension combinations, plus regression coverage for vendor-specific partitions, overload resolution, and diagnostics involving sizeless RVV types.

# Research: sources/gcc/gcc/gimple-ssa-pta-constraints.cc

## Purpose

This file is the constraint builder for GCC's tree/GIMPLE-based points-to analysis. Its job is to translate SSA names, declarations, memory references, calls, returns, aggregates, globals, and function summaries into a uniform set of pointer-analysis constraints consumed by the structalias solver. It supports both intraprocedural construction (`intra_build_constraints`) and interprocedural construction (`ipa_build_constraints`).

## Important APIs and Data Structures

- `vi_for_tree`: global `hash_map<tree, varinfo_t>` that interns GCC `tree` nodes into pointer-analysis variable descriptors.
- `call_stmt_vars`: global `hash_map<gimple *, varinfo_t>` used to synthesize per-call "use" and "clobber" summary variables.
- `constraint_pool` and `new_constraint(...)`: allocator and constructor for `constraint` objects.
- `process_constraint(...)`: central normalization point before constraints are appended. It rejects useless non-pointer flows, rewrites invalid `&ANYTHING` on the LHS into `*ANYTHING`, and decomposes awkward forms such as double-dereferences through temporary scalar nodes.
- `constraint_expr` / `ce_s`: the local expression form used while lowering trees into solver constraints. The file relies heavily on the three expression kinds `SCALAR`, `ADDRESSOF`, and `DEREF`.
- `get_constraint_for_1(...)`, `get_constraint_for(...)`, `get_constraint_for_rhs(...)`, `get_constraint_for_address_of(...)`, `get_constraint_for_ptr_offset(...)`, `get_constraint_for_component_ref(...)`: the lowering family that maps GIMPLE/tree expressions into one or more `constraint_expr` values.
- `create_variable_info_for_1(...)` and `create_variable_info_for(...)`: construct `varinfo_t` objects for ordinary decls, heap placeholders, globals, restrict-qualified objects, and field-sensitive subvariables.
- `create_function_info_for(...)`: creates a function summary object plus synthetic slots for clobbers, uses, static chain, result, fixed arguments, and varargs.
- `init_base_vars(...)`: creates the distinguished abstract objects `NULL`, `ANYTHING`, `STRING`, `ESCAPED`, `NONLOCAL`, `ESCAPED_RETURN`, `STOREDANYTHING`, and `INTEGER`, and seeds the base constraints that make conservative reasoning work.
- `find_func_aliases(...)`: main statement walker for constraint generation from PHIs, assignments, calls, returns, and asm statements.
- `find_func_clobbers(...)`: IPA-only walker that builds memory-use and memory-clobber summaries for each function.
- Public namespace entry points: `lookup_vi_for_tree`, `lookup_call_use_vi`, `lookup_call_clobber_vi`, `get_fi_for_callee`, `init_constraint_builder`, `delete_constraint_builder`, `intra_build_constraints`, and `ipa_build_constraints`.

## Control Flow

- Initialization begins in `init_constraint_builder()`, which allocates the global maps, initializes the fake-decl obstack, and seeds the abstract base variables and their foundational constraints.
- Variable creation is lazy. `get_vi_for_tree(...)` consults `vi_for_tree` and falls back to `create_variable_info_for(...)` when a `tree` has not yet been modeled.
- Lowering an expression proceeds through `get_constraint_for_1(...)`, which dispatches on tree kind. Special handling exists for default-def SSA names, global aliases, `ADDR_EXPR`, `MEM_REF`, component references, pointer arithmetic, conversions, constants, and aggregates.
- Field-sensitive modeling happens during `create_variable_info_for_1(...)`. The file collects field offsets, sorts them, detects overlaps, and either emits subvariables or falls back to one full variable when sizes or layout are not reliable.
- For intraprocedural PTA, `intra_build_constraints()` first creates variable infos for parameters, result-by-reference, and static chain, then walks every PHI and statement in `cfun` and calls `find_func_aliases(...)`.
- For IPA PTA, `ipa_build_constraints()` first creates function summaries and global variable infos, then iterates over each eligible function body and runs both `find_func_aliases(...)` and `find_func_clobbers(...)`.
- Call handling is split. `find_func_aliases_for_call(...)` handles value flow through calls, builtin special cases, escape behavior, aggregate returns, and call-chain propagation. `find_func_clobbers(...)` separately records the reachable memory that a function uses or clobbers.
- Final visibility is through dump output guarded by `dump_file` and `TDF_DETAILS`, which prints per-function or whole-analysis constraint batches.

## Dependencies

- Depends directly on GCC middle-end IR types and traversal helpers such as `tree`, `gimple`, `gcall`, PHI iterators, CFG iteration, SSA metadata, and tree layout helpers.
- Relies on `tree-ssa-structalias.h` for the underlying pointer-analysis types and globals such as `varinfo_t`, `varmap`, `constraints`, `new_var_info`, `first_vi_for_offset`, and the abstract variable IDs.
- Uses callgraph and variable-pool infrastructure (`cgraph`, `varpool`) to decide whether functions or globals are externally reachable and to model aliases, thunks, and initializers.
- Consumes attribute and function-effect metadata through `attribs.h`, `attr-fnspec.h`, `ipa-modref.h`, and builtin call classification.
- Uses dominance-free CFG iteration rather than a pass object of its own; this file is a service module invoked by the structalias analysis pipeline elsewhere.

## Integration Points

- The header `gimple-ssa-pta-constraints.h` exposes the lifecycle and lookup functions used by the surrounding pointer-analysis implementation.
- `lookup_vi_for_tree(...)` and the call-summary lookup helpers let later solver and summary consumers recover the abstract variable chosen for a source-level object or call site.
- `get_fi_for_callee(...)` is the bridge between call expressions and function-summary varinfos, including indirect-call fallback to `ANYTHING`.
- The resulting `constraints` vector is not solved here; this file only populates it so later PTA stages can compute points-to sets, escapes, and alias relations.
- Dump output is designed for GCC's pass-dump infrastructure, so this file integrates with standard `-fdump-tree-*` style debugging rather than bespoke logging.

## Risks

- Precision depends heavily on layout quality. Unknown sizes, overlapping fields, variable-sized objects, or disabled field sensitivity force conservative whole-object modeling.
- The file contains many conservative fallbacks for indirect calls, inline asm, external functions, and odd pointer arithmetic. Those are safe, but they expand `ANYTHING`, `NONLOCAL`, or `ESCAPED` aggressively and can reduce optimization quality.
- Call and builtin handling is manually enumerated. Missing a special case can silently degrade summary precision or misclassify clobbers/uses.
- The normalization logic in `process_constraint(...)` is central and subtle. Changes there can affect solver soundness, especially for dereference splitting and address-taken marking.
- IPA mode intentionally diverges from intra mode in several places, including global initializer handling and function-summary propagation. Regressions can appear only under LTO/IPA-style builds.

## Test/Build Signals

- The strongest built-in signal is dump output under `dump_file` with `TDF_DETAILS`, which prints initial constraints, per-function batches, global initializer constraints, and the final intraprocedural set.
- Distinct top-level drivers provide a natural validation split: `intra_build_constraints()` exercises single-function PTA lowering, while `ipa_build_constraints()` exercises cross-function summaries, alias targets, and global initialization.
- The file compiles only inside GCC's middle-end environment because it depends on extensive internal headers, global solver state, and callgraph data structures rather than standalone utilities.

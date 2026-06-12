# Research: sources/gcc/gcc/tree-ssa.cc

## Purpose
This file is the main utility implementation layer for GCC’s tree SSA infrastructure. It manages redirected PHI edge mappings, debug-info preservation during SSA rewrites, SSA verification, SSA lifetime setup/teardown, undefined-value helpers, maybe-undef propagation, and an address-taken optimization pass that rewrites memory-form locals back into SSA-friendly register form.

## Important APIs/Data Structures
- `edge_var_maps`: `hash_map<edge, auto_vec<edge_var_map>>` storing removed PHI arguments while CFG edges are redirected.
- Edge-map helpers: `redirect_edge_var_map_add`, `redirect_edge_var_map_clear`, `redirect_edge_var_map_dup`, `redirect_edge_var_map_vector`, `ssa_redirect_edge`, `flush_pending_stmts`.
- Debug-preservation helpers: `gimple_replace_ssa_lhs`, `target_for_debug_bind`, `insert_debug_temp_for_var_def`, `insert_debug_temps_for_defs`, `reset_debug_uses`, `find_released_ssa_name`.
- Verification core: `verify_ssa_name`, `verify_def`, `verify_use`, `verify_phi_args`, `verify_vssa`, and public `verify_ssa`.
- SSA lifecycle: `init_tree_ssa`, `delete_tree_ssa`.
- Undefinedness helpers: `ssa_defined_default_def_p`, `ssa_undefined_value_p`, `ssa_name_any_use_dominates_bb_p`, `mark_ssa_maybe_undefs`.
- Addressability rewrite helpers: `maybe_rewrite_mem_ref_base`, `non_rewritable_mem_ref_base`, `non_rewritable_lvalue_p`, `maybe_optimize_var`, `execute_update_addresses_taken`.
- `pass_update_address_taken`: pass wrapper for the address-taken rewrite.

## Control Flow
The file contains several mostly independent subsystems. During CFG edge rewrites, `ssa_redirect_edge()` captures destination PHI arguments into `edge_var_maps`, redirects the edge, and later `flush_pending_stmts()` reattaches the stored arguments to PHIs in the new destination. This lets CFG surgery preserve SSA PHI information across edge redirection.

Debug-info maintenance centers on preserving meaningful `DEBUG_BIND` values when SSA defs are replaced or removed. `gimple_replace_ssa_lhs()` inserts a temporary for the old lhs before mutation. `insert_debug_temp_for_var_def()` examines debug uses of a definition, tries to propagate an equivalent rhs/tree directly when safe, and otherwise inserts a synthetic debug bind temp before rewriting debug uses. `release_defs_bitset()` then removes defs in dependency order so debug propagation still has access to dominating definitions.

`verify_ssa()` is the structural integrity check. It walks all SSA names, confirms each definition statement and attached metadata are unique and type-consistent, computes dominators, then scans every PHI and statement use to ensure dominance, immediate-use lists, abnormal-edge marking, and virtual SSA threading all match invariants. `verify_vssa()` separately walks CFG state to ensure VUSE/VDEF and virtual PHI flow are consistent along successors. Failure ends in `internal_error`.

The undefined-value helpers classify empty/default definitions and `.DEFERRED_INIT`-derived partial initializations. `mark_ssa_maybe_undefs()` seeds definitely undefined names, then propagates a `TREE_VISITED` maybe-undef mark through PHIs unless the source name has a non-PHI use dominating the incoming edge’s source block, which would imply the name must be defined on that path.

`execute_update_addresses_taken()` is the largest transformation in the file. It scans statements and PHIs to collect locals whose address is actually taken, locals with partial/non-rewritable defs, and locals that can be converted back into gimple registers. It may clear `TREE_ADDRESSABLE`, toggle `DECL_NOT_GIMPLE_REG_P`, and then revisit all statements to rewrite `MEM_REF`/`BIT_FIELD_REF`/complex-part accesses into direct decl, `VIEW_CONVERT_EXPR`, `BIT_FIELD_REF`, or `BIT_INSERT_EXPR` forms. It handles special cases such as atomic compare-exchange, ASAN mark intrinsics, OpenMP SIMT arguments, debug binds, and loop-closed SSA updates. If any candidate was rewritten, it finishes with `update_ssa()` or `rewrite_into_loop_closed_ssa()`.

## Dependencies
- Core SSA/GIMPLE/CFG APIs from `ssa.h`, `tree-ssa.h`, `tree-cfg.h`, `tree-dfa.h`, and `gimple-iterator.h`.
- Folding and expression rebuilding from `fold-const.h`, `gimple-fold.h`, and `gimplify.h`.
- Loop/SSA maintenance from `tree-ssa-loop-manip.h`, `tree-into-ssa.h`, and `cfgloop.h`.
- Debug and diagnostics from `gimple-pretty-print.h` and `diagnostic-core.h`.
- Address-taken related target/runtime hooks from `asan.h`, `attribs.h`, and CFG expansion helpers.

## Integration Points
This file is effectively shared SSA runtime infrastructure. Many tree optimizers depend on `verify_ssa()`, edge redirection helpers, debug-preserving replacements, and undefinedness classification. The address-taken pass is a concrete GIMPLE optimization pass that feeds back into SSA renaming and can enable later scalar optimizations by converting stack-like locals into register-form SSA names.

## Risks
- The file mixes validation, mutation, and debug preservation; callers that misuse helpers such as `gimple_replace_ssa_lhs()` or forget `flush_pending_stmts()` can silently break SSA form.
- `verify_ssa()` is expensive and assumes `need_ssa_update_p(cfun)` is false; running it at the wrong time will cause internal failures.
- Address-taken rewriting has many shape checks around `MEM_REF`, vector inserts, volatile accesses, and type conversions; weakening those checks risks generating invalid GIMPLE or changing semantics.
- `mark_ssa_maybe_undefs()` stores state in `TREE_VISITED`, so other code must respect that temporary encoding.

## Test/Build Signals
The utility functions are validated indirectly by widespread SSA consumers. Strong signals include passing `verify_ssa()` under checking builds, correct debug-bind preservation after rewrites, successful CFG edge rewrites without PHI corruption, and profitable `execute_update_addresses_taken()` rewrites followed by successful `update_ssa()`/loop-closed SSA repair. The `addressables` pass requires `PROP_ssa` and finishes with `TODO_update_address_taken`.

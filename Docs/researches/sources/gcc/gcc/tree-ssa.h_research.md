# Research: sources/gcc/gcc/tree-ssa.h

## Purpose
This header exposes the public utility surface for GCC tree SSA support. It declares edge-redirection bookkeeping, SSA verification/lifecycle helpers, undefinedness predicates, maybe-undef marking, debug-preservation hooks, and the address-taken update entry point used by SSA-aware passes.

## Important APIs/Data Structures
- `struct edge_var_map`: records one removed PHI argument during edge redirection with `result`, `def`, and source `locus`.
- `edge_var_map_vector`: heap vector of `edge_var_map` entries.
- Redirect helpers: `redirect_edge_var_map_add`, `redirect_edge_var_map_clear`, `redirect_edge_var_map_dup`, `redirect_edge_var_map_vector`, `redirect_edge_var_map_empty`, `ssa_redirect_edge`, `flush_pending_stmts`.
- Debug/SSA mutation helpers: `gimple_replace_ssa_lhs`, `target_for_debug_bind`, `insert_debug_temp_for_var_def`, `insert_debug_temps_for_defs`, `reset_debug_uses`.
- Verification/lifecycle helpers: `verify_ssa`, `init_tree_ssa`, `delete_tree_ssa`.
- Undefinedness helpers: `ssa_defined_default_def_p`, `ssa_undefined_value_p`, `mark_ssa_maybe_undefs`, `ssa_name_any_use_dominates_bb_p`.
- Inline maybe-undef accessors: `ssa_name_maybe_undef_p()` and `ssa_name_set_maybe_undef()` store the mark in `TREE_VISITED`.
- Convenience inlines: `redirect_edge_var_map_def/result/location` and `checking_verify_ssa()`.
- `execute_update_addresses_taken()`: external entry for the address-taken rewrite pass implementation.

## Control Flow
As a header, this file does not implement pass control flow, but it defines the contracts that callers follow. CFG-mutating code can call `ssa_redirect_edge()` before redirecting an edge and `flush_pending_stmts()` afterward to restore PHIs. Passes that mutate defs can preserve debug bindings with `gimple_replace_ssa_lhs()` and `insert_debug_temps_for_defs()`. Diagnostic or cleanup code can query undefinedness and maybe-undef state through the inline helpers. Checking builds can call `checking_verify_ssa()` opportunistically without paying verification cost in non-checking configurations.

## Dependencies
- Depends on core GCC tree, SSA, bitmap, CFG, and GIMPLE types being available before inclusion.
- The inline maybe-undef helpers require `TREE_CODE`, `SSA_NAME`, `TREE_VISITED`, and `gcc_checking_assert`.
- Declared functions are implemented mainly in `tree-ssa.cc`.

## Integration Points
This header is included by optimization passes that need to preserve or validate SSA form. It is the main declaration bridge between generic SSA manipulation code and individual passes such as out-of-SSA lowering, warning passes, and addressability updates.

## Risks
- The maybe-undef API encoding state in `TREE_VISITED` is non-obvious; code that independently uses that bit on SSA names can conflict.
- `edge_var_map` ordering must remain aligned with PHI iteration order for `flush_pending_stmts()` to rebuild arguments correctly.
- Because much of the API is low-level, misuse by callers can preserve compile-time type correctness while breaking SSA invariants semantically.

## Test/Build Signals
Build-time signals are successful compilation of SSA passes against these declarations and checking-build use of `checking_verify_ssa()`. Runtime confidence comes from callers being able to redirect edges, update addresses-taken, and verify SSA without mismatched PHIs or debug-bind corruption.

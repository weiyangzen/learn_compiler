# Research: sources/gcc/gcc/tree-ssa-operands.cc

## Purpose
This file builds, updates, verifies, and tears down the SSA operand cache attached to GIMPLE statements. It is the core implementation for discovering real uses, virtual uses, and virtual defs from statement trees, linking them into immediate-use lists, and maintaining the per-function storage used by SSA-based optimization passes.

## Important APIs/Data Structures
- `class operands_scanner`: per-statement scanner that owns transient build state and drives operand parsing/finalization.
- Per-statement build members:
  - `build_uses`
  - `build_vdef`
  - `build_vuse`
  - `fn`
  - `stmt`
- Lifecycle helpers inside `operands_scanner`:
  - `build_ssa_operands`
  - `parse_ssa_operands`
  - `get_expr_operands`
  - `get_mem_ref_operands`
  - `get_tmr_operands`
  - `get_asm_stmt_operands`
  - `maybe_add_call_vops`
  - `finalize_ssa_defs`
  - `finalize_ssa_uses`
  - `finalize_ssa_stmt_operands`
- Per-function storage access:
  - `gimple_ssa_operands`
  - `create_vop_var`
  - `init_ssa_operands`
  - `fini_ssa_operands`
  - `ssa_operand_alloc`
  - `alloc_use`
- External maintenance/debug APIs implemented here:
  - `ssa_operands_active`
  - `verify_ssa_operands`
  - `free_stmt_operands`
  - `update_stmt_operands`
  - `swap_ssa_operands`
  - `verify_imm_links`
  - `dump_immediate_uses`
  - `dump_immediate_uses_for`
  - `unlink_stmt_vdef`
  - `single_imm_use_1`
  - `gather_imm_use_stmts`

## Control Flow
1. `init_ssa_operands` activates operand caching for a function, initializes buffer state, and creates the artificial `.MEM` VOP representative.
2. When a statement changes, `update_stmt_operands` checks that SSA operands are active, pushes `TV_TREE_OPS`, constructs an `operands_scanner`, and calls `build_ssa_operands`.
3. `build_ssa_operands` clears the volatile flag, starts a fresh build, calls `parse_ssa_operands`, then finalizes defs and uses into the statement cache.
4. `parse_ssa_operands` dispatches by `gimple_code`, giving special handling to asm, transaction, debug, return, switch, call, and assignment forms before recursively scanning tree operands.
5. `get_expr_operands` is the main recursive descent over trees. It distinguishes address taking, register uses, memory references, array/component references, constructors, unary/binary forms, and volatile access patterns, adding either real operands or virtual operands as needed.
6. Finalization rewrites the statement’s use list, links immediate-use nodes, preserves or clears VUSE/VDEF state, and marks virtual renaming as needed.
7. Verification/debug helpers rebuild the expected operand view and compare it against the cached view, while `free_stmt_operands` and `fini_ssa_operands` reclaim per-statement and per-function resources.

## Dependencies
- Relies on GCC tree/GIMPLE/SSA internals: `gimple`, `tree`, `ssa.h`, statement accessors, immediate-use link functions, and `gimple_df` per-function data.
- Uses garbage-collected allocation for operand memory blocks and a free-list for `use_optype_d` nodes.
- Depends on timevar profiling (`TV_TREE_OPS`) and debugging/printing facilities for validation and diagnostics.
- Uses call flags, addressability, volatility, and alias-oriented VOP concepts from the broader middle-end.

## Integration Points
- This file is the maintenance layer behind every pass that queries or mutates GIMPLE SSA operands; callers use the public entrypoints rather than building operand lists by hand.
- Immediate-use infrastructure is integrated here: adding/removing use nodes updates def-use chains used widely across the optimizer.
- Virtual operands tie the file into alias/memory SSA style reasoning through the artificial `.MEM` representative and per-statement VUSE/VDEF fields.
- Statement mutation paths depend on `update_stmt_operands` and `free_stmt_operands` to keep caches synchronized with the actual tree structure.

## Risks
- The implementation mixes recursive tree scanning, intrusive linked lists, freelists, and SSA renaming flags; a small mistake can create latent IR corruption rather than an immediate crash.
- Correctness depends on subtle distinctions between real operands and virtual memory operands, especially around `ADDR_EXPR`, volatility, asm constraints, and call clobber flags.
- The code assumes callers keep `gimple_modified_p` and SSA lifecycle sequencing correct; if a pass mutates statements without refreshing operands, subsequent optimizers may read stale caches.
- Immediate-use link verification exists because list integrity bugs are plausible and hard to diagnose once the chain is corrupted.

## Test/Build Signals
- Strong correctness signals come from `verify_ssa_operands` and `verify_imm_links`, which explicitly detect stale operand caches and broken use-list links.
- `timevar_push/pop (TV_TREE_OPS)` shows operand rebuilding is a measurable hot path and therefore performance-sensitive.
- Debug dumping functions (`dump_immediate_uses`, `debug_immediate_uses_for`) are built-in observability hooks for compiler test failures involving SSA def-use state.
- Successful SSA-based optimization tests implicitly exercise this file because operand cache creation and immediate-use maintenance are foundational to tree-SSA passes.

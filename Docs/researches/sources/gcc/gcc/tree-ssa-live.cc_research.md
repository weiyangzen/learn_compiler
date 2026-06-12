# Research: sources/gcc/gcc/tree-ssa-live.cc

## Purpose
This file implements SSA-tree liveness infrastructure used in several related roles: partition-based SSA name grouping for out-of-SSA and live-range work, removal of unused locals and lexical scopes before RTL expansion, computation of partition live-in/live-out sets, a lighter-weight stack-variable liveness analysis, and on-demand virtual operand liveness queries. It is a shared utility file rather than a single optimization pass.

## Important APIs/Data Structures
- `var_map` management:
  `init_var_map`, `delete_var_map`, `var_union`, `partition_view_normal`, and `partition_view_bitmap` manage SSA-name partitions and optional compacted “views” over them.
- Scope/local cleanup support:
  `usedvars`, `set_is_used`, `is_used_p`, `mark_all_vars_used_1`, `mark_scope_block_unused`, `remove_unused_scope_block_p`, `clear_unused_block_pointer`, and `remove_unused_locals`.
- SSA partition liveness:
  `tree_live_info_d`, `new_tree_live_info`, `delete_tree_live_info`, `set_var_live_on_entry`, `live_worklist`, `calculate_live_on_exit`, and `calculate_live_ranges`.
- Stack-variable liveness approximation:
  `live_vars_map`, `compute_live_vars_data`, `compute_live_vars`, `live_vars_at_stmt`, and `destroy_live_vars`.
- Diagnostics and validation:
  `dump_var_map`, `dump_live_info`, `debug` overloads, and `verify_live_on_entry`.
- Virtual operand support:
  `virtual_operand_live::init`, `get_live_in`, and `get_live_out`.

The key persistent structures are `var_map` from the header and `tree_live_info_d`, which stores partition-based `livein`/`liveout` bitmaps per basic block plus work storage.

## Control Flow
The file has several independent control-flow paths:

`init_var_map` builds a partition map either for a whole function or for a loop region. Whole-function maps gather all non-fixed basic blocks into `vec_bbs`; loop-local maps instead record only the loop body and a membership bitmap. Partition views are then optionally compacted by `partition_view_init` plus `partition_view_fini`, producing dense partition numbering for active partitions only.

`remove_unused_locals` is a two-phase cleanup before RTL expansion. It first marks scope blocks unused, walks all basic blocks and PHIs to mark referenced variables/blocks, then optionally revisits clobbers, deferred-init intrinsics, and debug binds so it can drop ones that only mention dead locals. After that it prunes `cfun->local_decls`, clears stale block pointers from debug/clobber trees, and prunes lexical blocks with `remove_unused_scope_block_p`.

`calculate_live_ranges` builds full partition liveness. It allocates `tree_live_info_d`, seeds live-on-entry bits by scanning immediate uses of each partition representative in `set_var_live_on_entry`, propagates those bits backward with `live_worklist`/`loe_visit_block`, verifies consistency in checking builds, then derives `liveout` from successor `livein` plus PHI-edge uses.

`compute_live_vars` implements a separate bitmap fixpoint for automatic variable liveness at basic-block ends. It iterates reverse postorder until stable, using `compute_live_vars_1` to merge predecessor-active sets, scan PHIs and statements for loads/stores/address-taken references, and clear variables killed by clobbers. `live_vars_at_stmt` reuses the same scanner within one basic block up to a specific statement.

`virtual_operand_live` is on-demand and memoized. `get_live_out` scans backward within a block for the most recent `vdef`/`vuse`; if none is found, it asks `get_live_in`, which derives a merge from predecessor live-out values while ignoring DFS backedges.

## Dependencies
- GCC tree/SSA/GIMPLE core: `tree`, `gimple`, `ssa`, iterators, PHI APIs, immediate-use iteration.
- Partition and bitmap infrastructure: `partition.h`, `bitmap`, `bitmap_obstack`, `sbitmap`.
- CFG and loop utilities: `tree-cfg.h`, `cfganal.h`, `cfgloop.h`, `ipa-utils.h`.
- Debug/scope integration: `debug.h`, `dumpfile.h`, `diagnostic-core.h`, `debug_hooks`.
- Pass-timing and statistics helpers: `timevar`, `statistics_counter_event`.
- Virtual operand and memory-reference walking through `walk_stmt_load_store_addr_ops`.

## Integration Points
- Out-of-SSA and coalescing code depend on `var_map` partition creation and compact views.
- RTL expansion and debug-info generation depend on `remove_unused_locals` to prune dead locals without breaking lexical block or inline-scope expectations.
- Other optimizers can request partition liveness with `calculate_live_ranges` or stack-variable liveness with `compute_live_vars`.
- `virtual_operand_live` provides a reusable query object for passes that need memory SSA-like liveness without materializing a full analysis pass.
- Dump/debug helpers integrate with GCC’s internal diagnostics and checking configurations.

## Risks
- `remove_unused_locals` mixes correctness-sensitive debug-scope preservation with performance-oriented pruning; mistakes can silently corrupt debug info, inline context markers, or default-def ownership.
- Partition views remap indices without changing group membership; any caller that caches old indices across view changes would become invalid.
- The liveness model treats PHI uses specially and temporarily reuses `liveout` as a def-marking scratch area during initialization, which is efficient but subtle.
- The stack-variable liveness analysis is deliberately approximate; it is conservative for correctness but may overestimate lifetimes and reduce optimization opportunities.
- Virtual operand liveness assumes up-to-date backedge marking and specific virtual PHI conventions; stale CFG metadata can mislead its caching logic.

## Test/Build Signals
- Numerous `gcc_assert`/`gcc_checking_assert` checks validate partitions, region membership, and live-on-entry consistency in checking builds.
- `verify_live_on_entry` diagnoses multiple-def and missing-default-def anomalies and is invoked when `flag_checking` is enabled.
- `dump_var_map`, `dump_live_info`, and scope-block dump helpers provide direct observability in compiler dumps.
- Behavior changes should show up in tests that inspect optimized debug info, dead-local removal, out-of-SSA stability, and liveness-sensitive register allocation or stack packing.

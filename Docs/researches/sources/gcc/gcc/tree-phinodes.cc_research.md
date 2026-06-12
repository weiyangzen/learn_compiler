# Research: sources/gcc/gcc/tree-phinodes.cc

## Purpose

`tree-phinodes.cc` implements allocation, reuse, resizing, insertion, removal, and basic simplification helpers for GIMPLE PHI nodes. Its main job is to make SSA construction and CFG editing cheaper and safer by pooling PHI nodes, maintaining operand/use links correctly, and providing a small set of canonical utilities used across GCC’s SSA-updating code.

## Important APIs and Data Structures

- Allocation and reuse state:
  - `free_phinodes[NUM_BUCKETS - 2]`
  - `free_phinode_count`
  - `phi_nodes_reused`
  - `phi_nodes_created`
- Allocation helpers:
  - `allocate_phi_node(size_t len)`
  - `ideal_phi_node_len(int len)`
  - `make_phi_node(tree var, int len)`
  - `release_phi_node(gimple *phi)`
  - `resize_phi_node(gphi *phi, size_t len)`
- Public PHI mutation APIs:
  - `reserve_phi_args_for_new_edge(basic_block)`
  - `create_phi_node(tree, basic_block)`
  - `add_phi_arg(gphi *, tree, edge, location_t)`
  - `remove_phi_args(edge)`
  - `remove_phi_node(gimple_stmt_iterator *, bool)`
  - `remove_phi_nodes(basic_block)`
  - `set_phi_nodes(basic_block, gimple_seq)`
- Simplification/statistics:
  - `degenerate_phi_result(gphi *)`
  - `phinodes_print_statistics()`
- Internal structural helper:
  - `add_phi_node_to_bb(gphi *, basic_block)`

## Control Flow

- Allocation path:
  - `make_phi_node` computes an ideal capacity with `ideal_phi_node_len`, tries to reuse a pooled PHI via `allocate_phi_node`, zeroes the in-use portion, initializes the `GIMPLE_PHI` header, creates or attaches the result SSA name, and initializes immediate-use metadata for each argument slot.
- Reuse and resizing:
  - `allocate_phi_node` searches bucketed free lists by capacity before falling back to `ggc_internal_alloc`.
  - `resize_phi_node` allocates a larger PHI, copies the active payload, rebinds each argument’s immediate-use entry to the new storage, and leaves the old PHI ready for release.
  - `release_phi_node` delinks immediate uses and either returns the PHI to the appropriate free-list bucket or frees very large nodes directly.
- CFG edge growth support:
  - `reserve_phi_args_for_new_edge` is called when a predecessor edge is added. It ensures each PHI in the destination block has enough capacity, increments `nargs`, and initializes the new slot to represent a missing argument (`NULL_TREE`) until later fixup.
- Basic block integration:
  - `create_phi_node` builds a PHI sized to the block’s predecessor count and links it into the block’s PHI sequence with `add_phi_node_to_bb`.
  - `set_phi_nodes` replaces the block’s PHI sequence and updates each PHI’s owning basic block pointer.
- Argument insertion/removal:
  - `add_phi_arg` fills the slot corresponding to the incoming edge index, sets source location metadata, and marks abnormal-PHI participation on SSA names for abnormal edges.
  - `remove_phi_args` removes the matching argument from every PHI in a block by delegating to `remove_phi_arg_num`, which swaps the last live alternative into the removed slot and relinks immediate uses.
- Node removal and cleanup:
  - `remove_phi_node` optionally materializes debug temporaries for the result, removes the PHI from its sequence, releases the result SSA name when requested, and recycles the PHI node.
  - `remove_phi_nodes` repeatedly removes all PHIs from a block and clears the block’s PHI sequence.
- Simplification query:
  - `degenerate_phi_result` checks whether all non-self arguments are equivalent and returns the common value when the PHI is semantically redundant.

## Dependencies

- Core GIMPLE/tree/SSA infrastructure:
  - `tree.h`, `gimple.h`, `ssa.h`, `tree-ssa.h`
- Utility and folding support:
  - `fold-const.h`
  - `gimple-iterator.h`
- Memory management:
  - GCC garbage collector allocation and `vec` helpers
- Generated GTY support:
  - `gt-tree-phinodes.h`

## Integration Points

- SSA construction and SSA updating use these helpers whenever new PHIs must be created, resized, or removed after CFG edits.
- Loop and CFG transforms rely on `reserve_phi_args_for_new_edge`, `add_phi_arg`, and `remove_phi_args` to keep PHI arity synchronized with predecessor changes.
- Debug info preservation interacts with `remove_phi_node` through `insert_debug_temps_for_defs`.
- Immediate-use chains are maintained here so higher-level optimization passes can trust operand-def/use relationships after structural mutations.

## Risks

- Immediate-use maintenance is delicate. Functions like `resize_phi_node`, `remove_phi_arg_num`, and `release_phi_node` must relink or delink operand structures exactly right; mistakes here corrupt SSA use chains globally.
- PHI capacity and argument count are separate concepts. Bugs that mix them can lead to stale, uninitialized, or out-of-bounds operand slots.
- `reserve_phi_args_for_new_edge` intentionally leaves new slots as missing arguments until later fixup. Any pass that assumes the slot is immediately meaningful would mis-handle the transient state.
- Reuse is size-bucketed and partly heuristic. While good for allocation behavior, it increases the importance of full reinitialization so old contents cannot leak into new PHIs.

## Test/Build Signals

- Statistics counters and `phinodes_print_statistics()` provide an allocator-efficiency signal for PHI creation vs reuse.
- The file uses `gcc_assert` and `gcc_checking_assert` heavily around edge/block consistency, capacity bounds, and layout assumptions.
- Build/runtime signals also come from immediate-use integrity: many unrelated SSA passes will fail verification quickly if PHI manipulation here is wrong.
- The direct inclusion of `gt-tree-phinodes.h` indicates the file participates in GCC’s GC/type-tracing generation flow and must stay structurally consistent with GTY expectations.

# Research: sources/gcc/gcc/ira-build.cc

## Purpose
This file builds the internal representation used by GCC's Integrated Register Allocator (IRA). It constructs the loop-tree view of a function, creates allocnos and their objects, records live ranges, conflicts, preferences, and copies, and provides the flattening path that collapses hierarchical regional allocation data into the one-region form required before reload.

## Important APIs/Data Structures
The file is dominated by global IRA state:

- `ira_loop_tree_root`, `ira_loop_tree_height`, `ira_bb_nodes`, `ira_loop_nodes`
- `ira_regno_allocno_map`, `ira_allocnos`, `ira_object_id_map`
- `ira_prefs`, `ira_copies`

Key allocator-side data structures are:

- loop tree nodes representing the function, loops, and basic blocks
- allocnos, each tied to a pseudo register and region
- allocno objects, which are the unit of conflicts and live ranges
- live ranges, conflict vectors/bitsets, preferences, and copies

Important exported entry points include:

- `ira_build`
- `ira_destroy`
- `ira_flattening`
- `ira_create_allocno`
- `ira_set_allocno_class`
- `ira_create_allocno_objects`
- `ior_hard_reg_conflicts`
- `ira_traverse_loop_tree`
- `ira_parent_allocno`
- `ira_parent_or_cap_allocno`

Internal helpers worth noting are `create_loop_tree_nodes`, `form_loop_tree`, `create_cap_allocno`, `ira_loop_tree_body_rev_postorder`, conflict allocation/compression routines, and a large family of `initiate_*` / `finish_*` functions for lifecycle management.

## Control Flow
The file's lifecycle starts with initialization. `ira_build` calls `df_analyze`, allocates cost-vector pools, initializes allocno/pref/copy containers, creates loop-tree nodes, forms the loop tree, creates allocnos from RTL, computes costs, creates allocno objects, builds live ranges, and removes unnecessary regions.

If more than one region remains, the build continues with propagation and cap creation so lower-level allocnos have corresponding parent-region representatives. After that, the file tunes allocno costs, computes min/max live-range points and conflict ID ranges, builds conflicts, and adjusts conflict hard-reg costs for singleton-preferred registers. If real conflicts never appear, it collapses back to a simpler root-only model and materializes caller-save conflicts directly.

`ira_traverse_loop_tree` is the central traversal framework for many build phases. It visits loop nodes in preorder/postorder and can visit basic blocks in reverse postorder of the reverse CFG when a phase, such as live-range creation, wants a visitation order that tends to minimize fragmented range chains.

The allocno/object layer is incremental:

- `ira_create_allocno` allocates a region-local pseudo representative and attaches it to global and per-region maps
- `ira_create_allocno_objects` splits an allocno into one or two objects depending on mode/class constraints
- live-range helpers build linked lists of execution-point intervals per object
- conflict routines choose either sparse vectors or bit vectors depending on estimated profitability, then add, clear, and compress conflict sets

`create_caps` and `create_cap_allocno` build parent-region cap allocnos for border values, copying costs and conflict information upward.

`ira_flattening` is the file's other major control-flow block. It transforms hierarchical regional IRA state into the top-level form used after spill/reload preparation. It chooses the surviving top-level allocno per emitted pseudo, merges live ranges and conflicts upward when pseudos stayed the same, rebuilds conflicts when new pseudos were introduced, rewrites or discards copies, removes lower-level allocnos and caps, rebuilds regno maps, and optionally recompresses live ranges.

`ira_destroy` then tears down the entire structure by freeing loop-tree nodes, preferences, copies, allocnos, cost-vector pools, and live-range storage.

## Dependencies
The file depends on the RTL and register-allocation side of GCC:

- RTL objects and register metadata from `rtl.h`, `regs.h`, and `insn-config.h`
- dataflow analysis from `df.h`
- IRA core declarations from `ira.h` and `ira-int.h`
- loop and CFG infrastructure from `cfgloop.h`
- sparse sets for conflict rebuilding

It is tightly coupled to other IRA phases such as cost computation, emit-time data, live-range compression, and conflict building, many of which are declared elsewhere and called from this file.

## Integration Points
`ira_build` is effectively the constructor for the allocator's working model. Later IRA phases consume the allocnos, objects, conflicts, costs, and copies produced here.

`ira_flattening` integrates directly with emit/reload preparation. The comments explicitly position it as the bridge from multi-region allocation to the one-region IR needed by reload.

Debug and developer workflows also integrate here through dump helpers like `ira_debug_copy`, `ira_debug_copies`, and `ira_debug_allocno_copies`, plus verbose dump summaries controlled by `internal_flag_ira_verbose`.

## Risks
This file is heavily stateful. Many phases mutate shared global arrays, maps, and linked structures in place, so ordering is critical and partial rebuilds are hard to reason about.

The flattening path is especially risky because it merges live ranges, conflicts, and costs across region levels while also accounting for renamed pseudos and memory-optimized destinations. A mistake there can produce inconsistent top-level allocnos or stale conflict data.

Conflict representation is intentionally adaptive, switching between vectors and bitsets for memory/performance reasons. That improves scalability but increases the number of invariants around min/max IDs, growth, and duplicate compression.

The file also repurposes existing flags such as `BB_VISITED` during traversal, which is efficient but easy to misuse if another phase assumes those flags are free at the same time.

## Test/Build Signals
The file contains strong internal validation and observability:

- `ira_assert` checks throughout construction and flattening
- optional `ENABLE_IRA_CHECKING` validation in `check_allocno_creation`
- verbose dump output summarizing regions, allocnos, conflicts, copies, preferences, and ranges
- structured init/destroy symmetry that provides a clear lifecycle boundary

No standalone tests were run here. In practice, this file is exercised by GCC register-allocation and reload test coverage, especially cases with loops, region splitting, pseudo renaming, and hard-register pressure.

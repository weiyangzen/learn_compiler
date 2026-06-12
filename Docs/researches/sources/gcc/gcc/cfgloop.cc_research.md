# Research: sources/gcc/gcc/cfgloop.cc

## Purpose
`cfgloop.cc` is GCC's main natural-loop discovery and loop-structure maintenance implementation. It builds the loop forest from dominators, maintains parent/child loop relationships and per-BB loop ownership, records loop exits, provides loop-body traversal/query helpers, and verifies loop-structure invariants after CFG changes.

## Important APIs/Data Structures
- Core loop-tree construction APIs: `init_loops_structure`, `flow_loops_find`, `alloc_loop`, `flow_loop_tree_node_add`, `flow_loop_tree_node_remove`, `add_bb_to_loop`, `remove_bb_from_loops`, `delete_loop`, `cancel_loop_tree`.
- Query helpers: `flow_loop_nested_p`, `superloop_at_depth`, `flow_bb_inside_loop_p`, `find_common_loop`, `get_loop_body`, `get_loop_body_in_dom_order`, `get_loop_body_in_bfs_order`, `get_loop_body_in_custom_order`, `get_loop_exit_edges`, `single_exit`, `loop_latch_edge`, `loop_preheader_edge`, `loop_exit_edge_p`, `loop_exits_to_bb_p`, `loop_exits_from_bb_p`, `bb_loop_depth`.
- Exit bookkeeping structures: `loop_exit`, `loop_exit_hasher`, `loops::exits`, and APIs `record_loop_exits`, `rescan_loop_exit`, `release_recorded_exits`.
- Verification and diagnostics: `flow_loop_dump`, `flow_loops_dump`, `verify_loop_structure`, `dump_recorded_exits`.
- Iteration-bound storage/queries near the end of the file: `record_niter_bound`, `get_estimated_loop_iterations*`, `get_max_loop_iterations*`, `get_likely_max_loop_iterations*`, `mark_loop_for_removal`, `loops_list::walk_loop_tree`.

## Control Flow
- Loop discovery starts in `flow_loops_find`:
  - Compute dominators.
  - Initialize or reuse the `loops` container and its synthetic root loop.
  - Traverse blocks in reverse completion order.
  - Identify headers via `bb_loop_header_p`, allocate/reuse `loop` objects, and reset all non-fixed blocks to the root loop initially.
  - Insert loops into the loop tree and compute member blocks with `flow_loop_nodes_find`, which walks backward from latch candidates through predecessors dominated by the header.
  - Determine whether each discovered loop has a single latch or multiple latches.
- Tree maintenance is explicit:
  - `flow_loop_tree_node_add` links a loop under a parent and rebuilds its `superloops` vector recursively through `establish_preds`.
  - `flow_loop_tree_node_remove` detaches a loop from its parent's sibling list.
- Loop-body enumeration helpers build different traversal orders depending on consumer needs:
  - DFS against latch direction (`get_loop_body` / `get_loop_body_with_size`).
  - Dominator-tree order (`get_loop_body_in_dom_order`).
  - BFS or custom sort orders.
- Exit bookkeeping is incremental when enabled:
  - `record_loop_exits` allocates the hash table and scans all CFG edges once.
  - `rescan_loop_exit` maps a single CFG edge to the loops it exits, inserting or deleting `loop_exit` chains as edges change.
  - `get_loop_exit_edges` uses recorded exits when available, else rescans loop-body successors.
- Verification is comprehensive:
  - `verify_loop_structure` checks loop sizes, header/latch placement, direct `loop_father` ownership, preheader/simple-latch states, irreducible markings, and cached iteration expressions.
  - When irreducible-loop state is tracked, it recomputes it and compares flags to the saved values.

## Dependencies
- Depends on [`sources/gcc/gcc/cfgloop.h`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/cfgloop.h) for loop/loops type definitions and public declarations.
- Uses generic CFG wrappers from [`sources/gcc/gcc/cfghooks.h`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/cfghooks.h), dominator services from `cfganal.h`, and GIMPLE support for header-phi heuristics and verification of released SSA names.
- Uses `sreal.h` and dump infrastructure for profile-sensitive diagnostics.
- Interacts with global compiler structures `cfun`, `current_loops`, dominance info, and dump streams.

## Integration Points
- Supplies the central loop metadata consumed by analysis in [`sources/gcc/gcc/cfgloopanal.cc`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/cfgloopanal.cc).
- Supplies mutation helpers and invariants required by transforms in [`sources/gcc/gcc/cfgloopmanip.cc`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/cfgloopmanip.cc).
- Is updated incrementally by generic CFG wrappers in [`sources/gcc/gcc/cfghooks.cc`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/cfghooks.cc), especially through `rescan_loop_exit`, `add_bb_to_loop`, and `remove_bb_from_loops`.
- Provides dump/verify support for loop optimization passes and debug builds.

## Risks
- The loop tree is derived from dominance and then maintained incrementally; stale dominator info or missed membership repairs can invalidate the entire structure.
- `flow_loop_tree_node_remove` nulls `superloops` without recursively re-establishing descendants; callers must reattach or discard loops correctly.
- Exit bookkeeping is optional state (`LOOPS_HAVE_RECORDED_EXITS`). Mutations must honor whether that state is active or consumers may observe stale exit lists.
- Multiple-latch loops are tolerated in discovery but many later transforms require preheaders/simple latches; incorrect state-flag handling causes downstream assumptions to fail.
- Verification relies on dominance being available or recomputable. Partial CFG states during transformation windows can trip these checks if exposed too early.

## Test/Build Signals
- `verify_loop_structure` is the primary runtime signal for correctness.
- `flow_loops_dump`, `flow_loop_dump`, `dump_recorded_exits`, and CFG dumps give direct visibility into loop topology and exit bookkeeping.
- Successful recalculation of irreducible flags via `mark_irreducible_loops` serves as an additional structural cross-check.
- Iteration-bound accessors at the end of the file expose cached loop facts used by optimization heuristics; mismatches there often indicate loop metadata corruption.

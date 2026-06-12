# Research: sources/gcc/gcc/sched-rgn.cc

## Purpose
This file implements GCC's region-based RTL instruction scheduler. It partitions a function CFG into scheduling regions, computes interblock legality and profitability for motion inside each region, builds dependence information, and then schedules each region block-by-block. It also registers the first scheduling pass, second scheduling pass, fusion pass, and live-range-shrinkage pass entry points that ultimately route into region scheduling.

## Important APIs/Data Structures
- Global region state is stored in `nr_regions`, `rgn_table`, `rgn_bb_table`, `block_to_bb`, `containing_rgn`, `ebb_head`, `current_nr_blocks`, `current_blocks`, and `target_bb`.
- `candidate` represents a possible source block for the current target block. It tracks validity, whether motion is speculative, relative source probability, and the split/update block lists needed for liveness repair.
- `bblst` and `edgelst` are compact table-backed list descriptors used while building target-source motion metadata.
- Interblock analysis relies on `dom`, `prob`, `pot_split`, `ancestor_edges`, `rgn_edges`, and `rgn_nr_edges` to encode dominators, reachability, probability, and edge splitting information inside a region.
- Speculative scheduling uses `check_live_1`, `update_live_1`, `check_live`, `update_live`, `find_conditional_protection`, `is_conditionally_protected`, `is_prisky`, and `is_exception_free` to reject unsafe motion and patch liveness for accepted motion.
- The scheduler frontend exports `sched_rgn_init`, `sched_rgn_finish`, `rgn_setup_region`, `sched_rgn_compute_dependencies`, `sched_rgn_local_init`, `sched_rgn_local_finish`, `sched_rgn_local_free`, `rgn_setup_common_sched_info`, `rgn_setup_sched_infos`, and `schedule_insns`.
- Pass integration is expressed through `rest_of_handle_live_range_shrinkage`, `rest_of_handle_sched`, `rest_of_handle_sched2`, `rest_of_handle_sched_fusion`, and the `pass_*` classes and `make_pass_*` factory functions.

## Control Flow
At the top level, `schedule_insns()` is the main entry point. It installs region-specific scheduler callback tables, runs `haifa_sched_init()`, initializes region metadata with `sched_rgn_init(reload_completed)`, allocates the `not_in_df` bitmap used by speculative-liveness checks, schedules each region if the debug counter allows it, then tears down region and Haifa state.

Region formation happens in `sched_rgn_init()`:
- decide whether to force single-block regions based on reload mode, CFG regularity, and interblock scheduling flags;
- otherwise compute dominators when needed and call `find_rgns()`;
- `find_rgns()` dispatches either to `sel_find_rgns()` for selective pipelining or to `haifa_find_rgns()` for the standard region builder;
- `haifa_find_rgns()` performs a DFS over the CFG to identify loop headers and loop nesting, then a second traversal to form reducible loop-based regions, optionally extending or splitting oversized regions, and finally falls back to single-block regions for leftover blocks.

Per-region scheduling is driven by `schedule_region(rgn)`:
- call `rgn_setup_region(rgn)` to make region-local globals point at the current region;
- skip disabled regions early;
- compute dependencies with `sched_rgn_compute_dependencies(rgn)`;
- compute interblock metadata with `sched_rgn_local_init(rgn)`;
- assign priorities and extend the ready list;
- optionally initialize weighted register-pressure tracking for each EBB;
- iterate each region-local EBB, remove notes, unlink block notes, set `target_bb`, and call `schedule_block(...)`;
- after each block, save DFA state for fallthrough reuse and free target metadata for multi-block regions;
- finish the ready list, local region data, and per-block dependencies.

Legality for interblock motion is built around `compute_trg_info(trg)`. For every source block after the target in region topological order, it checks domination and source probability, computes split edges, marks whether motion would be speculative, filters out speculative candidates if disabled, and builds split/update block lists used later by liveness repair.

Speculative register safety is enforced by `check_live_1()` and `update_live_1()`. The first walks `SET`/`CLOBBER` destinations, normalizes subregs and parallel sets, and rejects motion if any produced register is live into any split block. The second mirrors that walk to mark produced registers live on update blocks after a speculative move.

## Dependencies
- The file depends on GCC RTL, CFG, dominance, profile, debug-counter, and printing infrastructure through its include list.
- It consumes the shared scheduler contracts from `sched-int.h` and selective-scheduler hooks from `sel-sched.h`.
- Region formation depends on CFG traversal primitives, block/edge iterators, and dominance data.
- Speculative-move validation depends on dataflow liveness via `df_get_live_in`.
- Scheduling proper depends on the Haifa scheduler frontend and dependence system through global pointers such as `current_sched_info`, `sched_deps_info`, and functions like `compute_priorities`, `schedule_block`, and `free_block_dependencies`.

## Integration Points
- This file installs the `common_sched_info` hooks via `rgn_setup_common_sched_info()` and the scheduler/dependence callback tables via `rgn_setup_sched_infos()`.
- It interoperates with selective scheduling through `sel_sched_p()`, `sel_find_rgns()`, `flag_selective_scheduling`, `flag_selective_scheduling2`, and `run_selective_scheduling()`.
- It integrates with register-pressure scheduling by disabling pressure tracking for newly created regions and initializing per-EBB pressure info when weighted pressure scheduling is active.
- It integrates with GCC's pass manager through the `pass_live_range_shrinkage`, `pass_sched`, `pass_sched2`, and `pass_sched_fusion` classes and their `gate()`/`execute()` methods.
- Debug and visualization hooks include `debug_candidate`, `debug_candidates`, `debug_regions`, `dump_region_dot`, `debug_dependencies`, and `dump_rgn_dependencies_dot`.

## Risks
- The implementation is highly stateful: many globals change meaning per region and per target block. Reentrancy is effectively impossible, and missed cleanup would poison later regions.
- Region formation mutates `edge->aux` temporarily for numbering and DFS bookkeeping. Any new code that assumes `aux` is free during these phases could break region analysis.
- `compute_trg_info()` sizes `bblst_table` from region edge counts and target positions, then relies on duplicate suppression plus `gcc_assert(bblst_last <= bblst_size)` to avoid overflow. That is safe only if the derivation stays aligned with future CFG changes.
- Speculative motion safety hinges on accurate liveness and region membership, including the `not_in_df` escape hatch for newly generated blocks. That makes CFG surgery around scheduling especially fragile.
- Register-pressure scheduling is explicitly disabled for newly created regions because liveness is not updated for them. That comment documents a known semantic limitation.

## Test/Build Signals
- Almost the entire implementation is compiled only under `#ifdef INSN_SCHEDULING`.
- The pass gates show the build/runtime conditions for entry: `flag_live_range_shrinkage`, `flag_schedule_insns`, `flag_schedule_insns_after_reload`, `flag_sched2_use_superblocks`, `flag_selective_scheduling`, `flag_selective_scheduling2`, and debug counters such as `sched_func`, `sched2_func`, and `sched_region`.
- The file contains many `gcc_assert` checks around region membership, saved state sizing, scheduled-insn counts, dependence-pool emptiness, and speculative CFG assumptions, indicating assertion-heavy validation rather than isolated tests.
- Debug output and dot-dump hooks are first-class diagnostics, which is a strong signal that scheduler verification commonly depends on dump inspection during compiler testing and bring-up.

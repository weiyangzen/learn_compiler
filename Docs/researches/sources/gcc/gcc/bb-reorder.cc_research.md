# Research: sources/gcc/gcc/bb-reorder.cc

## Purpose
`bb-reorder.cc` implements three RTL CFG layout passes for GCC: basic-block reordering, hot/cold block partitioning, and computed-goto duplication. The file is responsible for turning CFG/profile information into a better linear block order, reducing taken branches, creating longer fallthrough traces, and repairing control-flow edges that cross hot/cold section boundaries so later assembly emission remains legal for the target.

## Important APIs/data structures
- `struct target_bb_reorder default_target_bb_reorder` and `this_target_bb_reorder` store target-local state, currently the cached unconditional jump length used by duplication and branch-fixup heuristics.
- `struct bbro_basic_block_data` is per-basic-block scratch state for the software trace cache (STC) algorithm: trace membership, visit state, cached priority, and heap bookkeeping.
- `struct trace` records `first`, `last`, `round`, and `length` for each discovered trace.
- `bb_heap_t` is a Fibonacci heap keyed by `bb_to_key`, used to choose the next trace seed.
- Major internal entry points:
  - `find_traces`, `find_traces_1_round`, `rotate_loop`, `connect_traces`
  - `reorder_basic_blocks_simple`, `reorder_basic_blocks_software_trace_cache`, `reorder_basic_blocks`
  - `find_rarely_executed_basic_blocks_and_crossing_edges`, `fix_up_fall_thru_edges`, `fix_crossing_conditional_branches`, `fix_crossing_unconditional_branches`
  - `duplicate_computed_gotos`, `maybe_duplicate_computed_goto`
  - `insert_section_boundary_note`
- Pass wrappers:
  - `pass_reorder_blocks`
  - `pass_duplicate_computed_gotos`
  - `pass_partition_blocks`

## Control flow
- Reorder pass:
  - `pass_reorder_blocks::execute` initializes CFG layout cleanup with `cfg_layout_initialize(CLEANUP_EXPENSIVE)`.
  - `reorder_basic_blocks` verifies RTL cfglayout mode, marks fallthrough-capable edges and DFS back edges, and dispatches to the selected algorithm.
  - The simple algorithm gathers candidate entry, unconditional, and conditional edges, sorts by execution count when optimizing for speed, greedily chains fallthrough sequences via `bb->aux`, then relinks the block chain.
  - The STC algorithm allocates `bbd`, discovers traces across multiple threshold rounds using profile counts and branch probabilities, optionally rotates loops or duplicates blocks, then connects traces.
  - After reordering, the pass relinks the block chain, runs CFG cleanup, finalizes cfglayout, and recomputes LUIDs for each basic block.
- Computed-goto duplication pass:
  - `pass_duplicate_computed_gotos::gate` restricts the optimization to non-size builds with expensive optimizations enabled.
  - `duplicate_computed_gotos` computes a size budget from the unconditional jump length and `param_max_goto_duplication_insns`, duplicates eligible computed-jump blocks into predecessors with `maybe_duplicate_computed_goto`, then cleans CFG and repairs partition metadata if anything changed.
- Partitioning pass:
  - `pass_partition_blocks::gate` rejects COMDAT, explicit section, naked, and certain LTO-main cases.
  - `pass_partition_blocks::execute` finds rarely executed blocks and crossing edges, marks the function as partitioned, inserts labels/jumps, converts illegal crossing fallthroughs, optionally rewrites crossing conditional jumps and unconditional jumps based on target reachability, updates crossing flags, clears scratch `aux` state, and may fully recompute DF state when EH landing pads are involved.
- Assembly-section integration:
  - `insert_section_boundary_note` scans the final block order and inserts exactly one `NOTE_INSN_SWITCH_TEXT_SECTIONS` when the order transitions from one partition to the other.

## Dependencies
- CFG and RTL infrastructure: `cfghooks.h`, `cfgrtl.h`, `cfganal.h`, `cfgbuild.h`, `cfgcleanup.h`, `rtl.h`, `emit-rtl.h`, `output.h`.
- Dataflow and register tracking: `df.h`, `regs.h`.
- Target hooks and backend limits: `backend.h`, `target.h`, `common/common-target.h`, `bb-reorder.h`.
- EH and section interaction: `except.h`, `stringpool.h`, `attribs.h`.
- Utility containers and allocators: `fibonacci_heap.h`, `alloc-pool.h`.

## Integration points
- Consumes profile counts/probabilities from basic blocks and edges to decide trace formation and edge desirability.
- Mutates `bb->aux`, CFG edges, emitted RTL notes, and potentially EH landing-pad structure.
- Coordinates with target branch-length capabilities through `HAS_LONG_COND_BRANCH`, `HAS_LONG_UNCOND_BRANCH`, and `get_uncond_jump_length`.
- Relies on later/adjacent CFG cleanup and cfglayout finalization to normalize the modified control-flow graph.
- Sets `crtl->bb_reorder_complete` and `crtl->has_bb_partition`, which affect later verification and emission behavior.

## Risks
- The file has heavy cross-coupling with CFG cleanup; comments explicitly note that later optimizations can accidentally undo required partition-crossing repairs.
- STC uses substantial scratch state in `bbd`, `bb->aux`, and heap membership; stale state or missed cleanup would corrupt subsequent passes.
- The partition pass has known DF/EH fragility: when EH landing pads exist, the file discards and rebuilds DF information because deferred rescans do not capture new-block artificial refs correctly.
- Architecture reachability assumptions are critical. Incorrect `HAS_LONG_*_BRANCH` behavior or jump-length estimation would generate invalid cross-section control flow.
- The computed-goto duplication logic is recursive and code-size sensitive; overly permissive duplication can grow functions aggressively.

## Test/build signals
- This file defines three pass factories: `make_pass_reorder_blocks`, `make_pass_duplicate_computed_gotos`, and `make_pass_partition_blocks`, which are the build-time registration points showing it is wired into the RTL pass pipeline.
- It emits dump output under `dump_file`, including STC rounds and final flow info, providing pass-level diagnostics when GCC is built/run with dumps enabled.
- There are no local selftests in this file; validation relies on RTL verifier behavior, CFG cleanup, DF recomputation, and end-to-end compiler tests that exercise block ordering, hot/cold partitioning, EH, and computed goto code generation.

# Research: sources/gcc/gcc/cfg.cc

## Purpose
`cfg.cc` provides GCC's low-level, IR-agnostic control-flow graph manipulation layer. It owns CFG object lifetime, block and edge allocation, redirection and removal, auxiliary storage for analyses, dump and debug helpers, profile-adjustment utilities, and original-to-copy mapping tables used by duplication and threading passes.

## Important APIs/Data Structures
The core runtime structures are `basic_block`, `edge`, and the per-function `control_flow_graph` object reached through `cfun->cfg`. Although `control_flow_graph` is declared in `cfg.h`, this file is responsible for initializing and maintaining its contents.

Major APIs group naturally:

- Lifecycle: `init_flow`, `free_cfg`, `alloc_block`, `expunge_block`, `compact_blocks`.
- Block linkage: `link_block`, `unlink_block`.
- Edge mutation: `unchecked_make_edge`, `cached_make_edge`, `make_edge`, `make_single_succ_edge`, `remove_edge_raw`, `redirect_edge_succ`, `redirect_edge_pred`.
- Temporary metadata: `alloc_aux_for_blocks`, `clear_aux_for_blocks`, `free_aux_for_blocks`, `alloc_aux_for_edge`, `alloc_aux_for_edges`, `clear_aux_for_edges`, `free_aux_for_edges`.
- Inspection: `dump_edge_info`, `debug`, `debug_bb`, `debug_bb_n`, `brief_dump_cfg`.
- Profile maintenance: `set_edge_probability_and_rescale_others`, `update_bb_profile_for_threading`, `scale_bbs_frequencies_profile_count`, `scale_bbs_frequencies`, `scale_strictly_dominated_blocks`.
- Duplication tracking: `initialize_original_copy_tables`, `reset_original_copy_tables`, `free_original_copy_tables`, `set_bb_original`, `get_bb_original`, `set_bb_copy`, `get_bb_copy`, `set_loop_copy`, `get_loop_copy`.

Internal helper functions such as `connect_src`, `disconnect_src`, `connect_dest`, `disconnect_dest`, `free_edge`, and `free_block` enforce the invariants of predecessor and successor vectors.

## Control Flow
`init_flow` bootstraps a function CFG by allocating `cfun->cfg` if needed, creating ENTRY and EXIT sentinel blocks, linking them as the initial list, clearing edge counts, and initializing flag-allocation masks and profile state.

`free_cfg` walks the basic-block list from ENTRY through EXIT, frees every outgoing edge before freeing each block, verifies that no edges remain and that dominance state was already released, then discards the CFG object itself.

Edge creation follows a layered path. `make_edge` checks for duplicates with `find_edge`; if none exist it delegates to `unchecked_make_edge`, which allocates an `edge_def`, initializes probability and endpoints, connects it into source and destination vectors, and triggers predictor maintenance hooks. `cached_make_edge` adds a bitmap-assisted fast path for bulk edge construction.

Edge mutation is intentionally primitive and non-duplicating. `remove_edge_raw` tears an edge out of prediction state, predecessor and successor vectors, and the GC heap. `redirect_edge_succ` and `redirect_edge_pred` rewire one endpoint while preserving the edge object.

Auxiliary storage uses obstacks. Allocation initializes a shared arena once, records the first object as a free marker, and either allocates per-block or per-edge zeroed payloads or just establishes the arena for later selective use. Freeing drops the whole arena and clears all `aux` pointers.

Profile utilities maintain probabilistic consistency after CFG rewrites. `set_edge_probability_and_rescale_others` updates one edge and rescales sibling outgoing edges where possible. `update_bb_profile_for_threading` adjusts a block's count and the taken edge's probability after jump threading proves that some executions leave along a particular edge. `scale_strictly_dominated_blocks` walks the dominator tree below a block and rescales all strictly dominated block counts.

Original-copy tracking uses three `hash_map` tables keyed by block or loop numbers. The functions make duplication bookkeeping optional by no-oping when the tables were never initialized.

## Dependencies
This file depends on core CFG hooks, dataflow (`df`), dominance and loop infrastructure, dumpfile support, and profile arithmetic types. It deliberately avoids IR-specific transformation logic, but it still touches CFG-adjacent global state such as dominance validity and branch-prediction metadata.

The implementation relies on GC allocation (`ggc_*`), `vec` containers for predecessor and successor lists, `obstack` allocation for transient pass metadata, and dominator-tree iterators for profile scaling.

## Integration Points
`cfg.cc` is foundational infrastructure for many optimization passes. Any pass that adds, removes, redirects, duplicates, or annotates blocks and edges should go through these APIs rather than patching vectors directly.

It also integrates with debug and verification workflows. `dump_edge_info`, `brief_dump_cfg`, and the `debug_*` helpers are shared observability tools used while diagnosing pass behavior. Profile-maintenance helpers integrate CFG edits with profile-guided optimization so later passes see approximately consistent frequencies and probabilities.

## Risks
This file is responsible for maintaining global CFG invariants, so mistakes are cross-cutting. The most important risks are predecessor or successor index corruption, mismatched edge counts, stale dominance state, and profile inconsistency after threading or redirection.

Auxiliary storage has arena-style lifetime semantics. If a pass assumes per-object frees or forgets to clear or free an arena, stale `aux` pointers can persist longer than intended.

The duplication tables are intentionally optional; callers that require them but forget to initialize them will silently lose mapping information because setter functions no-op in that state.

## Test/Build Signals
The file contains many `gcc_assert` guards around object state, edge vector updates, arena usage, and original-copy table lifetime. Debug dumping is rich and likely the primary runtime signal when CFG corruption is suspected.

Good validation signals include verifier runs after CFG rewrites, bootstrap or torture tests that exercise edge creation and redirection, profile-guided tests that stress probability rescaling, and duplication or threading tests that rely on original-copy mappings and dominator-based frequency adjustment.

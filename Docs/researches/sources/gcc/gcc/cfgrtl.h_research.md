# Research: sources/gcc/gcc/cfgrtl.h

## Purpose

`cfgrtl.h` is the public RTL CFG manipulation interface for the functionality implemented in `cfgrtl.cc`. It does not define data structures itself; instead, it exposes the operations that other GCC RTL passes use to delete or duplicate insns, construct blocks, redirect edges, manage cfglayout mode, clean up dead edges, print RTL with block context, and repair hot/cold partition metadata. In practice, the header is the contract that makes the RTL-specific CFG layer callable from the rest of the backend.

## Important APIs and Data Structures

- The header exports instruction and block ownership routines:
  `delete_insn`, `delete_insn_and_edges`, `delete_insn_chain`, `create_basic_block_structure`, `compute_bb_for_insn`, `free_bb_for_insn`, `entry_of_function`, `update_bb_for_insn_chain`, `update_bb_for_insn`, `unlink_insn_chain`, and `init_rtl_bb_info`.
- It exports CFG-query helpers:
  `contains_no_active_insn_p`, `forwarder_block_p`, `can_fallthru`, `bb_note`, `block_label`, `get_last_bb_insn`, and `find_bbs_reachable_by_hot_paths`.
- It exports edge and jump mutation entry points:
  `try_redirect_by_replacing_jump`, `emit_barrier_after_bb`, `force_nonfallthru_and_redirect`, `insert_insn_on_edge`, `prepend_insn_to_edge`, `commit_one_edge_insertion`, `commit_edge_insertions`, and `update_cfg_for_uncondjump`.
- It exports broader CFG/layout maintenance hooks:
  `fixup_partitions`, `purge_dead_edges`, `purge_all_dead_edges`, `fixup_abnormal_edges`, `relink_block_chain`, `duplicate_insn_chain`, `cfg_layout_initialize`, `cfg_layout_finalize`, and `break_superblocks`.
- It exports dumping support through `print_rtl_with_bb` and probability-note synchronization through `update_br_prob_note`.
- The signatures show the core data model this API expects callers to understand: `rtx`, `rtx_insn`, `rtx_note`, `rtx_code_label`, `basic_block`, `edge`, `dump_flags_t`, `hash_set<basic_block>`, `loop`, and `copy_bb_data`.

## Control Flow

Although this header contains declarations only, the exported surface implies a specific caller workflow:

1. A pass can construct or remap block ownership with `create_basic_block_structure`, `compute_bb_for_insn`, `update_bb_for_insn_chain`, `update_bb_for_insn`, and `free_bb_for_insn`.
2. It can then perform local instruction surgery with `delete_insn`, `delete_insn_and_edges`, `delete_insn_chain`, or `unlink_insn_chain`, using `bb_note`, `block_label`, and `get_last_bb_insn` to preserve block boundaries and label semantics.
3. For CFG edits, it can attempt direct jump simplification through `try_redirect_by_replacing_jump`, force explicit non-fallthrough edges with `force_nonfallthru_and_redirect`, or queue edge code motion through `insert_insn_on_edge`/`prepend_insn_to_edge` followed by `commit_one_edge_insertion` or `commit_edge_insertions`.
4. After instruction simplification, it can repair the CFG with `purge_dead_edges`, `purge_all_dead_edges`, `fixup_abnormal_edges`, `update_cfg_for_uncondjump`, and `fixup_partitions`.
5. For layout-changing passes, the lifecycle is explicit: enter with `cfg_layout_initialize`, possibly split superblocks or duplicate instruction chains, rebuild block order with `relink_block_chain`, and leave with `cfg_layout_finalize`.
6. For debugging or diagnostics, callers can render the RTL stream with `print_rtl_with_bb`, reconcile branch notes with `update_br_prob_note`, and compute hot-path reachability sets with `find_bbs_reachable_by_hot_paths`.

## Dependencies

- The header assumes the includer already has definitions for GCC RTL and CFG types such as `rtx`, `rtx_insn`, `rtx_note`, `rtx_code_label`, `basic_block`, `edge`, `dump_flags_t`, `hash_set`, `loop`, and `copy_bb_data`. That makes it a thin declaration layer rather than a self-contained API boundary.
- `hash_set<basic_block>` in `find_bbs_reachable_by_hot_paths` creates a direct dependency on GCC's template containers in addition to CFG types.
- `duplicate_insn_chain` depends on loop/copy metadata types, showing that the interface participates in block duplication and loop-aware cloning workflows rather than only primitive CFG edits.
- The include guard `GCC_CFGRTL_H` is the only compile-time protection in the file; there are no local includes to satisfy missing types for the caller.

## Integration Points

- This header is the integration seam between generic RTL passes and the RTL CFG implementation in `cfgrtl.cc`. Any pass that needs RTL-aware edge insertion, block construction, or cfglayout transitions can do so through these declarations.
- The API spans both ordinary linear RTL CFG mode and cfglayout mode. The presence of `cfg_layout_initialize`, `cfg_layout_finalize`, `relink_block_chain`, and `break_superblocks` means consumers are expected to coordinate with GCC's layout-reordering machinery, not just manipulate isolated edges.
- The declarations also expose DF-sensitive and partition-sensitive services indirectly. Functions such as `compute_bb_for_insn`, `update_bb_for_insn`, `fixup_partitions`, and dead-edge cleanup are intended to be used in contexts where CFG, dataflow, and hot/cold section state must remain coherent.
- The header exports both low-level primitives and higher-level repair helpers. That suggests callers are expected to compose transformations from these routines rather than replicate RTL CFG invariants locally.

## Risks

- The API is broad and low-level. Many functions mutate fundamental compiler state, but the header does not encode preconditions in types. Callers must know when they are in RTL CFG mode versus cfglayout mode, when DF is live, and when partition metadata needs repair.
- Several declarations are easy to misuse in isolation. For example, deleting insns without the matching edge cleanup, or queuing edge insertions without a later commit, can leave the CFG and RTL chain temporarily inconsistent.
- The header exposes specialized services such as `duplicate_insn_chain`, `force_nonfallthru_and_redirect`, and `fixup_partitions` without local documentation beyond the function names. Correct use depends on understanding the implementation-side invariants in `cfgrtl.cc`.
- Because the file only forward-declares behavior, signature changes here are high-impact. Any mismatch between the header and the implementation or any caller assumptions about ownership/lifetime will break a large cross-section of RTL passes at compile time or, worse, at optimizer runtime.

## Test and Build Signals

- The file itself provides almost no direct test signal beyond being a centralized declaration list. Its main build signal is that the exported signatures must stay consistent with `cfgrtl.cc` and with the transitive GCC types visible to includers.
- The breadth of the declarations implies heavy compile-time integration coverage: if these prototypes drift, many RTL passes should fail to compile. That is the primary static safety net visible from the header alone.
- The absence of inline documentation beyond names and types means runtime verification is delegated to the implementation. In practice, the strongest correctness signals for this interface come from the verifier and checking routines implemented in `cfgrtl.cc`, not from the header itself.

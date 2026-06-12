# Research: sources/gcc/gcc/cfgrtl.cc

## Purpose

`cfgrtl.cc` is GCC's RTL-specific control-flow graph manipulation implementation. It bridges the generic CFG layer to RTL instruction chains, so block/edge edits also preserve RTL layout, jump targets, dataflow bookkeeping, hot/cold partitioning, and cfglayout-mode block reordering. The file explicitly advertises five responsibility areas: CFG-aware instruction deletion, edge insertion and commit, CFG repair after instruction simplification, abnormal-edge cleanup, and internal helpers for mapping instructions to basic blocks and redirecting edges.

## Important APIs and Data Structures

- Exported routines implemented here include instruction/block maintenance (`delete_insn`, `delete_insn_chain`, `create_basic_block_structure`, `compute_bb_for_insn`, `update_bb_for_insn_chain`, `update_bb_for_insn`), CFG queries (`contains_no_active_insn_p`, `forwarder_block_p`, `can_fallthru`, `bb_note`, `block_label`, `get_last_bb_insn`), edge mutation (`try_redirect_by_replacing_jump`, `insert_insn_on_edge`, `prepend_insn_to_edge`, `commit_one_edge_insertion`, `commit_edge_insertions`, `force_nonfallthru_and_redirect`), CFG cleanup (`purge_dead_edges`, `purge_all_dead_edges`, `fixup_abnormal_edges`, `fixup_partitions`), duplication/reordering (`duplicate_insn_chain`, `relink_block_chain`, `cfg_layout_initialize`, `cfg_layout_finalize`, `break_superblocks`), and dumping/verification support (`print_rtl_with_bb`, `update_br_prob_note`, `find_bbs_reachable_by_hot_paths`, `init_rtl_bb_info`).
- Core data structures are `basic_block`, `edge`, and RTL node types such as `rtx_insn`, `rtx_note`, `rtx_code_label`, and `rtx_jump_table_data`. The implementation depends heavily on per-insn `BLOCK_FOR_INSN`, block endpoints (`BB_HEAD`, `BB_END`), optional cfglayout-only block fragments (`BB_HEADER`, `BB_FOOTER`), and edge flags such as `EDGE_FALLTHRU`, `EDGE_EH`, `EDGE_ABNORMAL`, `EDGE_CROSSING`, and `EDGE_SIBCALL`.
- Two file-static GTY roots, `cfg_layout_function_header` and `cfg_layout_function_footer`, hold leading/trailing notes that are only meaningful in cfglayout mode and are reattached when layout finalization rebuilds the linear RTL stream.
- Dataflow integration is explicit. Many mutations call `df_insn_delete`, `df_insn_change_bb`, `df_bb_refs_record`, `df_bb_delete`, or `df_set_bb_dirty`, so CFG edits and DF state stay synchronized.
- Verification logic is substantial rather than incidental. `rtl_verify_flow_info`, `rtl_verify_flow_info_1`, `rtl_verify_edges`, `rtl_verify_bb_insns`, `rtl_verify_bb_pointers`, `rtl_verify_fallthru`, `rtl_verify_bb_layout`, and `verify_insn_chain` encode the invariants this module expects after transformations.

## Control Flow

The file's control flow is organized around a few recurring maintenance pipelines rather than a single pass:

1. Instruction and basic-block ownership maintenance.
   `create_basic_block_structure` either reuses an existing `NOTE_INSN_BASIC_BLOCK`/block pair or allocates a new block, wires note placement around labels, links the block into the block list, records DF references, and immediately updates `BLOCK_FOR_INSN`. `compute_bb_for_insn`, `free_bb_for_insn`, `update_bb_for_insn_chain`, and `update_bb_for_insn` then refresh or clear the instruction-to-block mapping as later passes edit the RTL chain.

2. Instruction deletion and edge-sensitive cleanup.
   `delete_insn` removes or converts labels, updates nonlocal-goto label lists, decrements label use counts for jumps, label operands, and jump tables, and informs DF when real instructions disappear. `delete_insn_and_edges` adds a CFG step: if the removed instruction was effectively the block terminator, it calls `purge_dead_edges` to reconcile the successor list.

3. Edge redirection and non-fallthrough repair.
   `try_redirect_by_replacing_jump` is the fast path. It tries to eliminate or simplify a source block's terminating jump when all surviving successors can target one block, handling three cases: remove the jump and create a fallthrough, retarget an existing simple jump, or replace a more complex jump with a generated unconditional jump plus barrier maintenance. If that fails, `redirect_branch_edge` and `patch_jump_insn` rewrite labels inside normal jumps, tablejumps, and `asm goto` operands. Partition-crossing metadata is repaired afterward by `fixup_partition_crossing`.

4. Deferred edge insertion.
   `insert_insn_on_edge` and `prepend_insn_to_edge` queue sequences in `e->insns.r`. `commit_edge_insertions` first calls `fixup_partitions`, optionally verifies flow info, then walks all CFG edges and hands queued work to `commit_one_edge_insertion`. That function chooses among inserting into the destination, inserting into the source, or splitting the edge; emits the queued insns; handles inserted returns and internal jumps; and creates sub-basic-blocks when sequences contain jumps after RTL expansion.

5. Dead-edge and abnormal-edge repair.
   `purge_dead_edges` trims stale EH and branch edges after previous transformations changed a block terminator. It removes obsolete EH notes, filters exception/nonlocal-goto edges based on the current terminating instruction, recomputes branch/fallthrough successors for simple and conditional jumps, and rebalances probabilities when optimization is enabled. `purge_all_dead_edges` applies that block-by-block. `fixup_abnormal_edges` addresses another repair pattern: if a pass appended instructions after an abnormal call or internally-throwing insn instead of on the edge, it walks backward to the true throwing/calling insn, shrinks the block, and migrates the trailing insns onto the fallthrough edge.

6. Cfglayout mode lifecycle.
   `cfg_layout_initialize` switches to cfglayout hooks, records effective endpoints, marks nonlocal-goto targets, and runs `cleanup_cfg` with `CLEANUP_CFGLAYOUT`. `fixup_reorder_chain` later linearizes blocks according to `bb->aux`, reconnects headers/footers and function-level prologue/epilogue note chains, then patches jumps, labels, and synthetic forwarder/return blocks so the final instruction stream matches the reordered CFG. `relink_block_chain` rebuilds `prev_bb`/`next_bb`, clears transient aux/header/footer state unless staying in cfglayout, and compacts block numbering. `cfg_layout_finalize` restores normal RTL CFG hooks, performs special exit-fallthrough fixups when needed, rebuilds jump labels, deletes dead jump tables, and runs checking verifiers.

7. Hot/cold partition maintenance.
   `find_bbs_reachable_by_hot_paths` performs a worklist traversal from entry through non-cold successors. `find_partition_fixes` uses that reachability to detect blocks still marked hot but now reachable only through cold paths. `fixup_partitions` deletes unreachable blocks first, then converts such blocks to cold and repairs incoming/outgoing crossing metadata, including forcing formerly fallthrough edges to become explicit jumps when a section boundary now intervenes. After block reordering is complete, it also re-groups the basic-block chain so hot/cold partitions appear in contiguous regions.

## Dependencies

- Include dependencies show that this module sits at the intersection of backend RTL, CFG analysis/build/cleanup, dataflow, loop metadata, block reordering, profiling, and RTL dumping: `rtl.h`, `cfghooks.h`, `df.h`, `emit-rtl.h`, `cfganal.h`, `cfgbuild.h`, `cfgcleanup.h`, `bb-reorder.h`, `cfgloop.h`, `print-rtl.h`, `profile.h`, and related headers.
- The implementation relies on target hooks for jump generation and architectural constraints, such as `targetm.gen_jump`, `targetm.have_return`, `targetm.have_simple_return`, `targetm.have_epilogue`, and `targetm.cannot_copy_insn_p`.
- It also depends on global compilation state: `cfun`, `crtl`, `current_loops`, optimization flags, reload state, delayed-branch flags, profile status, and current IR mode (`IR_RTL_CFGRTL` vs `IR_RTL_CFGLAYOUT`).
- Several helpers assume services supplied elsewhere in GCC rather than in this file: edge creation/splitting/redirection, block compaction, unreachable-block deletion, jump inversion/redirection, and sub-basic-block discovery.

## Integration Points

- The file is the implementation behind the public declarations in `cfgrtl.h`, so RTL optimization passes reach it through that interface rather than through local statics.
- It registers and restores alternate CFG hooks when entering and leaving cfglayout mode, making it an integration boundary between ordinary RTL CFG manipulation and layout-aware reordering.
- `pass_free_cfg` shows one explicit pass-level integration: before the CFG is destroyed, the pass may force DF analysis for delayed branches, insert section boundary notes when partitions exist, and then clear `BLOCK_FOR_INSN`.
- Edge insertion and abnormal-edge fixup are designed for other RTL passes that need to materialize code on edges or that may temporarily leave the CFG inconsistent after local instruction rewrites.
- Verification and dumping helpers integrate with GCC's checking and diagnostics infrastructure, providing `checking_verify_flow_info`, `verify_insn_chain`, `error`, `internal_error`, and RTL dumps when invariants fail.

## Risks

- The file maintains multiple coupled representations at once: the CFG edge graph, the linear RTL insn chain, per-insn block ownership, DF state, and hot/cold section metadata. A transformation that updates only some of these will create latent corruption rather than an immediate localized failure.
- Label and jump-table accounting is delicate. `delete_insn`, `patch_jump_insn`, and jump replacement paths manually adjust `LABEL_NUSES` and reg notes; any missed decrement/increment would leave stale references or prematurely deletable labels.
- Partition handling is easy to violate. The code repeatedly guards against fallthroughs across hot/cold boundaries and against cold blocks dominating hot ones, which indicates that ordinary CFG simplifications can silently invalidate partition constraints unless `fixup_partitions` runs.
- Cfglayout mode carries extra hidden state in headers, footers, aux reorder chains, and detached function header/footer insn lists. Entering or leaving that mode at the wrong time, or forgetting to finalize, risks malformed block layout or broken `prev`/`next` instruction links.
- Several behaviors are architecture-sensitive. Jump duplication, redirection, and return materialization depend on target hooks and on whether the backend emits recognizable/simple jumps, so generic-looking transformations can fail on target-specific insn forms.

## Test and Build Signals

- This file contains extensive internal checking signals rather than standalone tests. `gcc_assert`, `gcc_checking_assert`, `fatal_insn`, `internal_error`, `checking_verify_flow_info`, and `verify_insn_chain` show that correctness is expected to be enforced through GCC checking builds and pass-time verification.
- `rtl_verify_edges` validates branch probabilities, EH metadata, abnormal edges, fallthrough adjacency, and partition-crossing annotations; `rtl_verify_bb_*` validates block notes, layout, and ownership. Those routines are strong indicators of the invariants downstream passes are expected to preserve.
- Dump support is built in through `dump_file`, `print_rtl_with_bb`, `rtl_dump_bb`, and DF dump hooks, which suggests that debugging and regression investigation for this file typically rely on RTL dumps and checking-enabled compiler runs.
- There are no direct unit tests or build recipes in the file itself. The most visible build-time contract is that it must compile inside GCC's RTL backend environment with the large set of dependent headers, target hooks, DF services, and CFG utilities available.

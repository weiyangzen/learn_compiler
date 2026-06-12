# Research: sources/gcc/gcc/reorg.cc

## Purpose
`reorg.cc` implements GCC's RTL delay-slot reorganization pass and the machine-dependent reorg pass wrapper. Its main job is to run after register allocation and final jump cleanup, identify instructions that require delay slots, fill those slots when safe, simplify the resulting control flow, and finally rewrite jumps-to-returns back into target return forms. The file is the last generic RTL scheduling/reorganization stage before final low-level cleanup.

## Important APIs/Data Structures
- `dbr_schedule(rtx_insn *first)`: top-level delay-slot scheduler. It builds instruction-order metadata, initializes resource/liveness support, runs the fill/relax passes up to two times, and performs final cleanup.
- `fill_simple_delay_slots(bool non_jumps_p)`: first-stage local filler that prefers already-nearby instructions and avoids code growth where possible.
- `fill_eager_delay_slots()`: more speculative branch-oriented filler that can steal from branch targets or fallthrough paths.
- `relax_delay_slots(rtx_insn *first)`: post-processing simplifier that threads branches, removes redundant control flow, and reconciles earlier local decisions.
- `make_return_insns(rtx_insn *first)`: converts synthetic jumps-to-end-label back into `return`/`simple_return` forms when safe.
- `emit_delay_sequence`, `add_to_delay_list`, `delete_from_delay_slot`, `delete_scheduled_jump`: helpers for constructing and maintaining `SEQUENCE` patterns that represent scheduled delay-slot bundles.
- `resource_conflicts_p`, `insn_references_resource_p`, `insn_sets_resource_p`: safety predicates layered on top of `resource.cc`'s resource model.
- `get_jump_flags`, `mostly_true_jump`, `get_branch_condition`, `condition_dominates_p`: branch-analysis helpers used by eager scheduling and threading.
- `skip_consecutive_labels`, `find_end_label`, `reorg_redirect_jump`, `update_block`: CFG/RTL-chain maintenance helpers that compensate for the pass operating after CFG-sensitive phases.
- Global state includes `unfilled_slots_obstack`, `function_return_label`, `function_simple_return_label`, `uid_to_ruid`, `max_uid`, and per-pass histograms like `num_insns_needing_delays`.
- Pass wrappers: `make_pass_delay_slots`, `pass_delay_slots`, `make_pass_machine_reorg`, and `pass_machine_reorg`.

## Control Flow
`rest_of_handle_delay_slots()` calls `dbr_schedule(get_insns())` when delayed branches are enabled. `dbr_schedule` first scans the RTL chain to find `max_uid`, build `uid_to_ruid`, discover the epilogue note, clear stale annul/target flags, and collect every instruction with nonzero `num_delay_slots` into `unfilled_slots_obstack`. It also canonicalizes conditional jump targets to the last of consecutive labels.

The pass then initializes liveness/resource tracking through `init_resource_info(epilogue_insn)`, resets synthetic return-label state, and runs up to `MAX_REORG_PASSES` iterations. Each iteration does:
1. `fill_simple_delay_slots(true)`
2. `fill_simple_delay_slots(false)`
3. `fill_eager_delay_slots()` unless the target forbids speculation
4. `relax_delay_slots(first)`

The simple filler searches around each unfilled slot, stopping on jumps, labels, throwing insns, and other structural barriers. It checks hazards using resource predicates, delay-slot eligibility hooks, branch direction, and note maintenance helpers. The eager filler handles conditional-branch-specific transforms such as stealing from target/fallthrough paths and annul-aware rewrites. `relax_delay_slots` then revisits the transformed CFG fragments to fold redundant jumps, merge delay sequences, optimize skip-over-one-insn patterns, and simplify threaded flows.

After the scheduling loop, the pass drops unused synthetic end labels, optionally reconstructs real return instructions via `make_return_insns`, deletes temporary `USE` insns created by `update_block`, dumps statistics if enabled, frees resource info, releases temporary obstack storage, and sets `crtl->dbr_scheduled_p = true`.

Separately, `pass_delay_slots::gate` only enables the pass when optimization is on, delayed-branch support is enabled, and the function has not already been DBR-scheduled. `pass_machine_reorg` is a thin wrapper that runs `targetm.machine_dependent_reorg()`.

## Dependencies
- Includes core RTL/backend headers such as `rtl.h`, `emit-rtl.h`, `recog.h`, `insn-attr.h`, `target.h`, and `tree-pass.h`.
- Depends directly on `resource.h` for resource marking and reconstructed liveness queries used in hazard checking.
- Uses branch prediction/profile metadata via `predict.h` and `REG_BR_PROB` notes.
- Relies heavily on target hooks and machine description predicates such as `num_delay_slots`, `eligible_for_annul_true/false`, `targetm.no_speculation_in_delay_slots_p`, `targetm.have_return`, `targetm.have_simple_return`, and `targetm.machine_dependent_reorg`.
- Uses RTL chain editing services like `redirect_jump`, `delete_related_insns`, `invert_jump`, `simplejump_p`, and `next_active_insn`.

## Integration Points
- Runs as the `"dbr"` RTL pass late in the backend pipeline, after register allocation and final jump optimization.
- Consumes and mutates low-level RTL notes, labels, `SEQUENCE` wrappers, branch targets, and synthetic `USE` insns.
- Coordinates with `resource.cc` to approximate live hard registers even though delay-slot filling mutates code after CFG/liveness data was originally computed.
- Hands off to target-specific machine reorganization through the separate `"mach"` pass.
- Uses `crtl->dbr_scheduled_p` to prevent duplicate execution.

## Risks
- The pass intentionally rewrites low-level control flow after CFG-sensitive analyses, so stale block/liveness assumptions are a constant risk. The file mitigates this with `uid_to_ruid`, `update_block`, resource recomputation, and repeated cleanup passes, but the phase remains fragile.
- Safety depends on target-provided delay-slot and annul predicates. Incorrect target hooks can silently miscompile by moving instructions across control or resource hazards.
- Synthetic `USE` insns and temporary end labels are bookkeeping devices that later code is not expected to understand; cleanup failures would leak malformed RTL.
- Exception edges and frame-related instructions are treated conservatively, but any missed corner case around `can_throw_internal`, epilogues, or shrink-wrapped returns can produce invalid scheduling.

## Test/Build Signals
- The file defines explicit RTL pass metadata (`pass_data_delay_slots`, `pass_data_machine_reorg`) and pass constructors, which is the main build integration signal.
- Internal consistency is guarded by several `gcc_assert` checks around return handling, delay-slot sequence shapes, and threading assumptions.
- Runtime observability comes from `dump_file` statistics tables (`num_insns_needing_delays`, `num_filled_delays`) and the `crtl->dbr_scheduled_p` completion flag.
- There are no selftests in this file; validation is mainly through backend execution on delay-slot targets and generic RTL pass testing.

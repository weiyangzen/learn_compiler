# Research: sources/gcc/gcc/rtl-ssa/changes.cc

## Purpose
- Implements the RTL SSA instruction-mutation engine.
- Verifies prospective changes, updates RTL and DF state, rebuilds SSA uses/defs around changed instructions, and queues late CFG repairs when edits invalidate control-flow assumptions.

## Important APIs/Data Structures
- `insn_change::print`: debugging surface for candidate rewrites.
- `function_info::verify_insn_changes`: checks placement feasibility and cross-change clobber conflicts.
- `changes_are_worthwhile`: compares original and replacement cost, including block-frequency weighting.
- Mutation pipeline helpers: `possibly_queue_changes`, `finalize_new_accesses`, `apply_changes_to_insn`, `process_uses_of_deleted_def`, and `add_placeholder_after`.
- Recognition helpers: `add_clobber`, `find_clobbered_access`, `recog_level2`, and `recog_internal`.
- Late repair entrypoint: `function_info::perform_pending_updates`.

## Control Flow
1. A pass prepares one or more `insn_change` objects with tentative new defs, uses, and move ranges.
2. `verify_insn_changes` confirms that all changes can be ordered within their legal ranges and that recog-added hard-register clobbers do not conflict across the batch.
3. `change_insns` temporarily removes old uses, marks old defs as superseded, updates stale notes, and walks changes backward to choose final placements while maintaining batch order.
4. Moved instructions get placeholder `insn_info` nodes so other move ranges can still reference stable list positions during the batch.
5. `finalize_new_accesses` rescans the final RTL pattern, turns temporary defs/uses into permanent ones, preserves explicit call clobbers and some memory defs, and records new instruction properties.
6. Old dead defs are removed, dead phi/live-out remnants are cleaned by `process_uses_of_deleted_def`, placeholders are resolved, then `apply_changes_to_insn` installs the final SSA state.
7. `perform_pending_updates` later handles deferred no-op deletions, jump simplifications, trap-induced edge removal, and dominance invalidation.

## Dependencies
- Uses target and RTL mutation infrastructure from `target.h`, `emit-rtl.h`, `cfghooks.h`, `cfgrtl.h`, and `sreal.h`.
- Depends on the full RTL SSA model from `internals.h`/`internals.inl`, including allocation helpers, use/def insertion, move-range operations, and block/insn traversal.
- Relies on GCC recognition and constraint machinery such as `recog`, `constrain_operands`, `check_asm_operands`, and `add_clobbers`.

## Integration Points
- This file is the implementation behind `function_info::change_insns`, `change_insn`, and `perform_pending_updates` declared in `functions.h`.
- It is the consumer of `change-utils.h`’s recognition and profitability helpers and the producer of updated SSA state used by all later RTL SSA analyses.
- Its deferred-CFG path explicitly tells callers that dominance and SSA become invalid after certain updates and must be recomputed.

## Risks
- The code intentionally permits temporary SSA inconsistency while changes are being staged; any early observer inside the batch would see invalid state.
- Placeholder-based movement and superseded-def reuse are compact but fragile, especially when multiple writes to the same resource are present.
- Some cleanup is deliberately deferred for complexity reasons, such as no-op removal and CFG edits, which means callers must honor the postconditions of `perform_pending_updates`.
- Recognition is sensitive to target patterns, reload state, and hard-register constraints, so behavior can vary significantly by backend and compilation phase.

## Test/Build Signals
- Extensive `dump_file` detail logging makes this a primary diagnostics surface for failed transformations.
- Heavy use of `gcc_assert`, `gcc_checking_assert`, and `gcc_unreachable` shows that checking builds are expected to police invariants here.
- Any pass that mutates RTL SSA instructions through the supported API will exercise this file; CFG-changing edits additionally exercise `perform_pending_updates`.

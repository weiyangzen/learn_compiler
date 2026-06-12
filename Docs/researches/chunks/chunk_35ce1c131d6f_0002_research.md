# Chunk Research: chunk_35ce1c131d6f_0002

Source path: `sources/gcc/gcc/lra-constraints.cc`
Line range: 7839-8064

## Scope And Purpose

This chunk covers the final update logic of `remove_inheritance_pseudos`, all of `undo_optional_reloads`, and the public `lra_undo_inheritance` entry point. Together these routines undo inheritance, split, and optional reload pseudos that did not survive assignment, restore affected RTL back to original pseudos or restore expressions, delete now-redundant moves/clobbers, and requeue changed instructions for another constraints pass.

The visible code is part of GCC LRA's post-assignment cleanup loop. It decides which generated pseudos can be kept, which must be removed, and how to repair instruction-recognition metadata after RTL mutation.

## APIs And Entry Points

- `undo_optional_reloads(void)` is a local helper that removes optional reload pseudos from `lra_optional_reload_pseudos` unless they should be kept because they belong to older subpasses, the original pseudo has a hard-register allocation, or the optional reload was inherited by a last-pass inheritance pseudo.
- `lra_undo_inheritance(void)` is the externally declared entry point for undoing inheritance/split transformations. It increments `lra_undo_inheritance_iter`, enforces `LRA_MAX_INHERITANCE_PASSES`, builds the `remove_pseudos` bitmap, calls `remove_inheritance_pseudos`, clears `restore_rtx` for inheritance and split pseudos, then invokes `undo_optional_reloads`.
- The chunk starts inside `remove_inheritance_pseudos(bitmap)`. The visible tail substitutes removed pseudos with their `restore_rtx`, updates or requeues changed insns, resets the chosen alternative to `LRA_UNKNOWN_ALT`, and dumps restored instructions when requested.

## Control Flow

At lines 7839-7869, `remove_inheritance_pseudos` finishes an instruction-level fallback path for cases not handled by earlier move-specific transformations. For each register occurrence in `curr_id->regs`, it checks `lra_reg_info[regno].restore_rtx`. If the pass is making changes and `regno` is in `remove_pseudos`, it calls `lra_substitute_pseudo_within_insn(curr_insn, regno, restore_rtx, false)` and records `restored_regs_p`; otherwise it records `kept_regs_p`.

After scanning an instruction, a nondebug insn with kept generated pseudos is pushed back onto LRA's processing stack with `lra_push_insn_and_update_insn_regno_info`, and its used alternative is invalidated through `lra_set_used_insn_alternative_by_uid(..., LRA_UNKNOWN_ALT)`. If the insn only had restored regs, it gets a lighter `lra_update_insn_regno_info` refresh. Optional dump output prints the restored insn. The function returns whether `remove_pseudos` was nonempty.

`undo_optional_reloads` first clones `lra_optional_reload_pseudos` into `removed_optional_reload_pseudos`. It removes entries from that local removal set when they must be kept:

- `restore_rtx == NULL_RTX`, treated as an optional reload from a previous subpass.
- The original pseudo referenced by `restore_rtx` already has a hard register in `reg_renumber`, because simply removing the optional reload could lengthen the original pseudo live range.
- The optional reload itself got a hard register and one of its defining moves shows that it was inherited through a new last-pass inheritance pseudo.

For optional reloads still marked for removal, `undo_optional_reloads` copies each pseudo's `insn_bitmap` before iterating so it can tolerate deletion and metadata mutation. For each live recog-data entry, it detects simple moves between the optional reload and its original restore pseudo and deletes them with `delete_move_and_clobber`. Nondeleted instructions are rewritten by substituting the optional reload with `restore_rtx`, then `lra_update_insn_regno_info` refreshes register-use metadata. A direct clobber of the optional reload is considered invalid to remap and triggers `gcc_unreachable`.

`lra_undo_inheritance` builds `remove_pseudos` in two passes. For inheritance pseudos, it removes entries that have `restore_rtx`, failed to get a hard register, and whose original pseudo did not receive a new allocation. For split pseudos, it removes entries when the restored original lacks a hard register or when the split pseudo got the same hard register as the original; otherwise the split is kept and counted. It logs keep/remove ratios, runs the removal transform, clears `restore_rtx` fields for all inheritance and split pseudos, removes optional reloads, dumps the function if anything changed, and returns the combined change flag.

## State And Data

- `lra_reg_info[regno].restore_rtx` is the central backpointer from generated inheritance, split, or optional reload pseudo to the original register/expression that should replace it if the generated pseudo is removed.
- `lra_inheritance_pseudos`, `lra_split_regs`, and `lra_optional_reload_pseudos` classify generated pseudos by transformation kind.
- `reg_renumber` records hard-register assignment results. This chunk treats negative values as failed allocation and nonnegative values as assigned hard registers.
- `new_regno_start` distinguishes pseudos created during the most recent constraints pass. `undo_optional_reloads` uses it to test only last-pass inheritance pseudos when deciding whether an optional reload was inherited.
- `lra_undo_inheritance_iter` limits repeated undo attempts. The limit comes from `LRA_MAX_INHERITANCE_PASSES`.
- Instruction state is updated through `lra_update_insn_regno_info`, `lra_push_insn_and_update_insn_regno_info`, `lra_set_used_insn_alternative_by_uid`, and `lra_insn_recog_data[uid]`.
- Dump state flows through `lra_dump_file`, `fprintf`, `dump_insn_slim`, and `lra_dump_insns_if_possible`.

## Dependencies

This chunk depends on local helpers and GCC RTL/LRA infrastructure defined outside the requested range:

- `remove_inheritance_pseudos`, `delete_move_and_clobber`, `fix_bb_live_info`, and `get_regno` are defined earlier in the same undo section.
- Inheritance and split pseudos are produced by earlier code such as `inherit_reload_reg`, invariant inheritance handling, and `split_reg`.
- `lra_substitute_pseudo_within_insn` performs the actual RTL substitution.
- `single_set`, `SET_SRC`, `SET_DEST`, `PATTERN`, `GET_CODE`, `CLOBBER`, `REG_P`, `SUBREG_P`, `REGNO`, `NONDEBUG_INSN_P`, `INSN_UID`, and bitmap iteration macros provide the RTL and bitmap operations.
- `lra_insn_recog_data[uid]->insn` and each pseudo's `insn_bitmap` connect generated pseudo numbers back to affected instructions.
- Global bitmaps and iteration counters are declared in `lra-int.h` and initialized/cleared by the broader LRA driver in `lra.cc`.

## Risks And Edge Cases

- The requested range begins after the start of `remove_inheritance_pseudos`, so the visible fallback path depends on earlier move-specific cases having already handled deletion and rewrite opportunities.
- `undo_optional_reloads` assumes `lra_reg_info[regno].restore_rtx` is a register when it evaluates `REGNO(lra_reg_info[regno].restore_rtx)` in the keep test. The producer of optional reload pseudos must maintain that invariant.
- Optional reload removal skips `uid` entries whose `lra_insn_recog_data[uid]` is already null because an earlier clobber may have been removed. This is intentional tolerance for mutation during the same cleanup pass.
- A `CLOBBER` of a removed optional reload pseudo is treated as unreachable rather than rewritten, because remapping clobbers to preexisting pseudos would corrupt liveness.
- `delete_move_and_clobber(insn, get_regno(dest))` uses the destination regno for the preceding-clobber deletion even when the optional reload is the source of the move. Correctness depends on the move/clobber patterns generated by the inheritance/reload code.
- The split-removal test keeps a split pseudo only when it got a different hard register from the original. This relies on `restore_rtx` identifying the original register and `reg_renumber` being current after assignment.
- `restore_rtx` for inheritance and split pseudos is cleared before optional reload undo runs. `undo_optional_reloads` only needs restore data for optional reload pseudos themselves plus membership in `lra_inheritance_pseudos`, but future maintainers should preserve that ordering deliberately.

## Unresolved Cross-Chunk References

- Lines before 7839 contain the start of `remove_inheritance_pseudos`, including live-info repair, reverse basic-block scanning, special move deletion cases, and chain rewrites. Those branches determine when the visible fallback path is reached.
- The creation sites for inheritance pseudos, split pseudos, and optional reload pseudos are outside this range, so the report infers their invariants from local fields such as `restore_rtx`, bitmap membership, and `reg_renumber`.
- The broader LRA driver decides when `lra_undo_inheritance` is called and when the global bitmaps are cleared between constraint/assignment iterations.
- `LRA_MAX_INHERITANCE_PASSES` is defined in `lra-int.h`, not this chunk.
- The behavior of `lra_substitute_pseudo_within_insn`, `lra_update_insn_regno_info`, `lra_push_insn_and_update_insn_regno_info`, and deletion bookkeeping is implemented elsewhere and is only consumed here.

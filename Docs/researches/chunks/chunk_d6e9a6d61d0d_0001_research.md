# Chunk Research: chunk_d6e9a6d61d0d_0001

Source path: `sources/gcc/gcc/reload1.cc`  
Line range: 1-8022

## Scope

This chunk covers the preamble and almost all of GCC's legacy RTL reload pass implementation. It defines reload-pass global state, register-elimination bookkeeping, spill-register selection, pseudo spill/reallocation coordination with IRA, reload inheritance, reload-register allocation, and the beginning of reload insn emission. The range ends inside `emit_reload_insns`, immediately after the comment describing the insertion order for input reloads, so final reload insertion, generated reload validation, output reload deletion, address reload deletion, increment reload generation, and generic `gen_reload` helpers are unresolved tail references.

## Main APIs And Entry Points

- `init_reload()` initializes target-dependent reload facts, including allowed spill indirection levels, symbolic indirect addressing, `double_reg_address_ok`, the reload obstack, and key regsets.
- `new_insn_chain()` allocates or recycles an `insn_chain` node and resets the per-insn reload flags.
- `compute_use_by_pseudos(HARD_REG_SET *, regset)` maps live pseudo sets to the hard registers assigned by `reg_renumber`.
- `grow_reg_equivs()` grows the global `reg_equivs` vector to `max_reg_num()`.
- `reload(rtx_insn *first, int global)` is the main reload pass driver. It returns whether immediate DCE is likely needed after reload.
- `calculate_elim_costs_all_insns()` is a pre-reload IRA-facing cost analysis pass for invariant equivalences.
- `eliminate_regs(rtx, machine_mode, rtx)` exposes recursive replacement of eliminable hard registers, delegating to `eliminate_regs_1`.
- `mark_home_live(int)` marks hard registers used as pseudo homes as ever-live.
- `elimination_target_reg_p(rtx)` reports whether an RTL register is an active replacement target in an elimination pair.
- `function_invariant_p(const_rtx)` tests the restricted invariant forms reload is willing to use for equivalences.
- `deallocate_reload_reg(int)` clears a reload's assigned register and the corresponding current-insn use mask.

Most other functions in this range are `static` helpers for the pass: equivalence substitution, elimination scanning, spill cost accounting, reload register choice, reload inheritance, and emission of input/output reload sequences.

## State And Data Structures

- `target_reload`, `this_target_reload`, and `spill_indirect_levels` hold target-scoped reload parameters.
- Per-pass reload state includes `reload_first_uid`, `caller_save_needed`, `reload_in_progress`, `reload_insn_chain`, `insns_need_reload`, `need_dce`, and the reload obstack markers `reload_startobj`, `reload_firstobj`, and `reload_insn_firstobj`.
- Pseudo and spill state is spread across `reg_last_reload_reg`, `reg_has_output_reload`, `reg_is_output_reload`, `reg_max_ref_mode`, `reg_old_renumber`, `reg_reloaded_contents`, `reg_reloaded_insn`, `reg_reloaded_valid`, `reg_reloaded_dead`, `n_spills`, `spill_regs`, `spill_reg_order`, `spill_reg_rtx`, `spill_reg_store`, `spill_reg_stored_to`, `spill_stack_slot`, and `spill_stack_slot_width`.
- Spilling/reallocation safety state includes `bad_spill_regs`, `bad_spill_regs_global`, `used_spill_regs`, `pseudo_previous_regs`, `pseudo_forbidden_regs`, `spilled_pseudos`, `changed_allocation_pseudos`, and `pseudos_counted`.
- Register elimination is tracked by `struct elim_table`: source register, replacement register, initial/current/previous offsets, target hook validity, prior validity, outside-MEM references, and canonical `from_rtx`/`to_rtx`. The backing table is initialized from `ELIMINABLE_REGS` or `RELOAD_ELIMINABLE_REGS`.
- Label-sensitive elimination state uses `first_label_num`, `num_labels`, `offsets_known_at`, and `offsets_at` to remember offsets at labels and disable eliminations when multiple incoming offsets disagree.
- Current-insn reload allocation uses many `HARD_REG_SET`s: `reload_reg_unavailable`, `reload_reg_used`, per-operand input/output/address masks, operand-address masks, `reload_reg_used_at_all`, `reload_reg_used_for_inherit`, and `reg_used_in_insn`.
- Reload inheritance and emission use `reload_inherited`, `reload_inheritance_insn`, `reload_override_in`, `reload_spill_index`, `reload_reg_rtx_for_input`, `reload_reg_rtx_for_output`, plus the sequence buckets beginning at line 7024.

## Control Flow

`reload()` first initializes recognition, save areas, pseudo home liveness, nonlocal-label save requirements, equivalence vectors, old allocation snapshots, forbidden/previous-register sets, and elimination tables. It then rewrites each pseudo's `regno_reg_rtx` through `alter_reg`, allocating stack slots for unassigned pseudos without usable equivalences. Before the main loop, it scans stores to disable impossible eliminations, handles stack-register asm clobber quirks, pre-spills hard registers that cannot be eliminated, optionally spills the hard frame pointer, and calls `finish_spills`.

The main reload loop repeatedly:

- Resets initial elimination and label offsets.
- Revalidates pseudo memory equivalences after elimination and either stores a direct `reg_equiv_mem`, records a reloadable `reg_equiv_address`, or allocates a stack slot.
- Sets up caller-save areas and stack alignment if the frame grew.
- Inserts caller-save insns when needed.
- Calls `calculate_needs_all_insns(global)`.
- Updates eliminability with `update_eliminables_and_spill()`.
- If eliminations are stable, calls `select_reload_regs()` and then `finish_spills(global)` for insns needing reloads.
- Repeats whenever spilling, frame-size changes, or elimination-offset verification indicates the pass must rescan.

After convergence, `reload()` marks successful eliminations for global allocation, deletes now-useless equivalence init insns, calls `reload_as_needed()` to physically emit reloads and apply final eliminations, rewrites unallocated pseudo `REG` RTXs into equivalent `MEM`s, updates debug bind locations, sets `reload_completed`, removes reload-only `USE`s/dead notes/CLOBBERs/no-op moves, validates asms, frees pass memory, fixes abnormal edges and basic-block splits, unshares RTL, restores pointer alignment assumptions, and returns `need_dce`.

## Reload Need Analysis

`calculate_needs_all_insns()` walks `reload_insn_chain`. It updates label offset knowledge, skips equivalence-init insns that will be deleted, transiently runs `eliminate_regs_in_insn`, calls `find_reloads` from `reload.cc`, optionally deletes expensive no-op memory moves, records `need_elim`, `need_reload`, and `need_operand_change`, restores transient RTL when elimination was only exploratory, and copies `rld` into the chain with `copy_reloads`.

`calculate_elim_costs_all_insns()` performs a similar walk for IRA cost modeling. It computes costs for pseudo invariant equivalences, calls `elimination_costs_in_insn()`, and feeds gains or failed eliminations into `ira_adjust_equiv_reg_cost`.

## Register Elimination

Elimination support is the largest subsystem in this chunk:

- `init_elim_table()` builds possible `from -> to` pairs and initializes `can_eliminate` from target hooks and frame-pointer constraints.
- `init_eliminable_invariants()` scans `REG_EQUIV` notes, records constant, invariant, and memory equivalences, allocates label-offset tables, resets reload-marked `USE` modes, and records widest paradoxical subreg modes.
- `set_initial_elim_offsets()`, `set_initial_label_offsets()`, `set_label_offsets()`, and `set_offsets_for_label()` maintain offset consistency across labels, jump tables, indirect labels, nonlocal gotos, and EH labels.
- `elimination_effects()` scans RTL to update offsets or disable elimination when source/target registers are modified incompatibly.
- `eliminate_regs_1()` recursively rewrites RTL, including special handling for bare eliminable hard regs, `PLUS` with constants, memory addresses, subregs, notes, debug insns, and invariant pseudo substitutions.
- `eliminate_regs_in_insn()` applies elimination to recognized operands, handles a common `SET dest, PLUS(reg, const)` fast path, emits clobbers when output pseudos become memory, validates/rerecognizes changed insns when possible, and removes stale `REG_DEAD` notes.
- `update_eliminables()` and `update_eliminables_and_spill()` re-query target conditions, propagate replacement-chain invalidations, adjust `frame_pointer_needed`, and spill newly non-eliminable hard registers.

Important risk: offset state is path-sensitive and tied to frame layout. The code repeatedly verifies initial offsets because stack slot allocation or target frame layout changes during reload can invalidate previous elimination assumptions.

## Spilling And Spill Register Selection

`order_regs_for_reload()` derives `bad_spill_regs` for an insn from fixed registers and hard regs live throughout or dead/set. `count_pseudo()` and `count_spilled_pseudo()` maintain `spill_cost`, `spill_add_cost`, and `hard_regno_to_pseudo_regno` so `find_reg()` can pick a low-cost hard register in the requested class without conflicting with earlier reloads.

`find_reload_regs()` sorts per-insn reloads with `reload_reg_class_lower()`, computes spill costs, allocates hard registers through `find_reg()`, records `used_spill_regs_local`, and copies the chosen reloads back into the chain. `select_reload_regs()` applies that to every insn needing reloads.

`spill_hard_reg()` marks all pseudos overlapping a hard register as spilled, with a stronger global bad-spill mark when the hard register is required because elimination failed. `finish_spills(global)` rebuilds the function-level `spill_regs` array, clears `reg_renumber` for spilled pseudos, asks IRA to reassign pseudos when possible, updates live sets and per-chain `used_spill_regs`, calls `alter_reg()` for changed allocations, and returns whether another reload scan is required.

## Reload As Needed And Inheritance

`reload_as_needed()` performs the final walk over `reload_insn_chain`. For each insn it forgets invalidated inherited reload values, applies final elimination when needed, re-runs `find_reloads` if earlier operand changes must be replayed, calls `choose_reload_regs()`, emits reload sequences with `emit_reload_insns()`, substitutes reload registers into the original insn with `subst_reloads`, fixes EH and argument-size notes, validates reload insns generated for asm operands, updates elimination offsets, handles auto-increment inheritance details, and invalidates inherited values across labels, calls, and setjmp-like calls.

`forget_old_reloads_1()` and `forget_marked_reloads()` invalidate cached reload contents when a pseudo or hard register is stored, unless the store is the current output reload establishing the value.

`choose_reload_regs()` is the main current-insn allocator. It initializes use masks, sorts reloads, tries inheritance when optimizing, searches prior reload registers via `reg_last_reload_reg`/`reg_reloaded_valid`, searches equivalent hard registers via `find_equiv_reg`, respects earlyclobbers and current-insn clobbers, allocates remaining reload regs with `allocate_reload_reg()`, retries without inheritance if allocation fails, removes related address reloads when inherited values make them unnecessary, applies `reload_override_in`, and records output reload pseudo/hard-register state.

Conflict and lifetime helpers include `mark_reload_reg_in_use()`, `clear_reload_reg_in_use()`, `reload_reg_free_p()`, `reload_reg_reaches_end_p()`, `reload_reg_rtx_reaches_end_p()`, `reloads_unique_chain_p()`, `gen_reload_chain_without_interm_reg_p()`, `reloads_conflict()`, `reload_reg_free_for_value_p()`, and `free_for_value_p()`.

## Reload Emission Visible In This Chunk

The visible emission section begins at line 7024. It defines sequence buckets for input, output, operand-address, other-address, and secondary reloads, along with `new_spill_reg_store` and `reg_reloaded_died`.

- `reload_adjust_reg_for_temp()` and `reload_adjust_reg_for_icode()` verify and mode-adjust scratch/intermediate registers for secondary reload patterns.
- `emit_input_reload_insns()` emits reload loads into the proper sequence bucket. It handles reload overrides, mode wrapping with `gen_lowpart_SUBREG`, auto-increment reloads through `inc_for_reload`, previous-insn redirection into the reload register, secondary/tertiary input reloads through target `secondary_reload` hooks and generated insn codes, and final `gen_reload` fallback.
- `emit_output_reload_insns()` emits stores from reload registers, handles secondary and tertiary output reloads, suppresses some stores that would be clobbered by the original insn, records stores in `new_spill_reg_store` when the reload register reaches the end, and forwards EH notes.
- `do_input_reload()` computes the effective input mode, adjusts the reload register mode, emits input reloads unless inherited, updates inherited `MEM` inputs, and may delete redundant earlier output reload stores.
- `do_output_reload()` computes output mode, diagnoses impossible asm constant outputs, updates `REG_UNUSED` notes for dead outputs, rejects output reloads for jumps, and calls `emit_output_reload_insns()`.
- `inherit_piecemeal_p()` allows multi-register reload copies to be treated as per-hard-register inheritance only when both source and destination can change mode to their raw modes.
- `emit_reload_insns()` starts by clearing sequence buckets, dumping reloads, clearing `new_spill_reg_store`, and invoking `do_input_reload()`/`do_output_reload()` for each reload. The body is cut off at line 8022 before it inserts the buckets around the original insn.

## Dependencies

This chunk depends on broad GCC RTL infrastructure:

- RTL object/model APIs from `rtl.h`, `rtl-iter.h`, `recog.h`, and `reload.h`, including `rtx`, `rtx_insn`, `PATTERN`, `REG_NOTES`, `find_reloads`, `subst_reloads`, `rld`, `n_reloads`, `reload_n_operands`, reload types, secondary reload classes, and replacement APIs.
- Register allocation state from `regs.h` and `ira.h`: `reg_renumber`, `regno_reg_rtx`, `REG_N_REFS`, `REG_FREQ`, `ira_conflicts_p`, IRA stack-slot reuse, pseudo reassignment, and allocation-change notifications.
- Dataflow and liveness APIs from `df.h`: live-in sets, use chains, `df_set_regs_ever_live`, debug rescans, and ABI clobber sets.
- CFG/EH helpers from `cfgrtl.h`, `cfgbuild.h`, and `except.h`: abnormal edge repair, block splitting, EH labels, and `REG_EH_REGION` propagation.
- Target hooks and machine descriptions: `targetm.can_eliminate`, `targetm.compute_frame_layout`, `targetm.frame_pointer_required`, `targetm.secondary_reload`, `targetm.hard_regno_mode_ok`, `targetm.secondary_memory_needed`, `targetm.preferred_reload_class`, `INITIAL_ELIMINATION_OFFSET`, register classes, ABI clobbers, mode sizes, memory-address predicates, and generated `GEN_FCN` reload patterns.
- Emission, validation, and diagnostics: `emit_insn`, `start_sequence`, `end_sequence`, `validate_change`, `constrain_operands`, `recog_memoized`, `fatal_insn`, `error_for_asm`, dump streams, and debug-printing helpers.

## Risks And Edge Cases

- The pass mutates RTL in place, sometimes speculatively, and relies on obstack snapshots and explicit restoration. Shared RTL and notes are a recurring hazard.
- Register elimination can become invalid after stack growth, caller-save insertion, constant-pool side effects, or target frame-layout changes. The loop's convergence and `verify_initial_elim_offsets()` checks are critical.
- Spill decisions must avoid nontermination: `pseudo_previous_regs` prevents reallocating pseudos back to registers they were spilled from, while `pseudo_forbidden_regs` prevents allocations that conflict with reload-register use.
- Multi-register modes, paradoxical subregs, big-endian stack-slot layout, and hard-register mode validity are all explicitly handled and can easily create invalid reload moves.
- Inline asm is treated as user-facing: impossible constraints produce diagnostics and sometimes delete invalid generated reloads, while compiler-generated impossible reloads are fatal.
- Reload inheritance is optimization-sensitive and deliberately disabled without optimization because of target-specific semantic hazards noted in comments.
- Auto-increment/decrement reloads require special inheritance invalidation and sometimes conversion to true post/pre increment forms.
- Output reload deletion and store caching are subtle: they depend on exact pseudo/hard-register identity, death/set information, and whether a reload register reaches the end of the generated sequence.

## Unresolved Cross-Chunk References

- `emit_reload_insns()` continues after line 8022. The final insertion order, inheritance bookkeeping updates, and cache finalization are not visible in this chunk.
- Forward-declared helpers whose definitions are after this range include `delete_output_reload`, `delete_address_reloads`, `delete_address_reloads_1`, `inc_for_reload`, `gen_reload`, and `emit_insn_if_valid_for_reload`.
- Several calls depend on reload machinery implemented in `reload.cc` or later in this file: `find_reloads`, `subst_reloads`, `remove_address_replacements`, `find_replacement`, `debug_reload_to_stream`, and secondary reload memory helpers.
- The exact semantics of `insn_chain` fields such as `live_throughout`, `dead_or_set`, and `used_spill_regs` come from headers and chain construction outside this chunk.

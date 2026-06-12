# Research: sources/gcc/gcc/reload1.cc

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_d6e9a6d61d0d_0001: lines 1-8022
- chunk_d59144469adf_0002: lines 8023-9099

## Synthesized Findings

### chunk_d6e9a6d61d0d_0001 lines 1-8022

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


### chunk_d59144469adf_0002 lines 8023-9099

# Chunk Research: chunk_d59144469adf_0002

Source path: `sources/gcc/gcc/reload1.cc`
Line range: 8023-9099

## Scope

This chunk covers the end of reload instruction insertion for a single RTL instruction, the post-insertion bookkeeping that records reload inheritance state, and helper routines used by reload emission and cleanup:

- final ordered emission of pre-insn and post-insn reload instruction lists;
- maintenance of spill-register equivalence arrays after reloads have been emitted;
- strict trial emission via `emit_insn_if_valid_for_reload_1` and `emit_insn_if_valid_for_reload`;
- reload move/add/unary/address generation via `gen_reload`;
- deletion of redundant output reloads and their address reloads via `delete_output_reload`, `delete_address_reloads`, and `delete_address_reloads_1`;
- autoincrement/autodecrement reload emission via `inc_for_reload`.

The chunk is in GCC's old reload pass and manipulates RTL (`rtx`, `rtx_insn`) directly. It assumes surrounding reload discovery, reload ordering, spill allocation, and per-insn arrays have already been prepared by earlier code.

## APIs

Visible static helpers introduced or completed in this range:

- `emit_insn_if_valid_for_reload_1(rtx pat) -> rtx_insn *`: emits `pat`, recognizes the resulting instruction, extracts operands, checks strict constraints with `constrain_operands(1, get_enabled_alternatives(insn))`, and deletes the attempted emission on failure.
- `emit_insn_if_valid_for_reload(rtx pat) -> rtx_insn *`: wrapper around the above that retries a `SET` as a two-element `PARALLEL` with a target flags-register clobber when `targetm.flags_regnum` is valid.
- `gen_reload(rtx out, rtx in, int opnum, enum reload_type type) -> rtx_insn *`: emits one or more RTL instructions to move or transform `in` into `out` for a reload. It returns the first emitted instruction, not necessarily the last.
- `delete_output_reload(rtx_insn *insn, int j, int last_reload_reg, rtx new_reload_reg)`: removes a previously emitted output reload if the current inherited reload makes it dead, after rechecking occurrence counts, basic-block boundaries, and intervening references.
- `delete_address_reloads(rtx_insn *dead_insn, rtx_insn *current_insn)`: before deleting a reload store, recursively deletes now-dead address reloads feeding its memory destination and recognizes a paired pre/post adjustment pattern around deleted auto-inc reloads.
- `delete_address_reloads_1(rtx_insn *dead_insn, rtx x, rtx_insn *current_insn)`: recursive scanner over an address expression that finds reload-register producers safe to delete.
- `inc_for_reload(rtx reloadreg, rtx in, rtx value, poly_int64 inc_amount)`: emits reload code for `PRE_INC`, `POST_INC`, `PRE_DEC`, `POST_DEC`, `PRE_MODIFY`, and `POST_MODIFY` style values.

The line range also finishes a larger enclosing routine from the previous chunk. That routine consumes arrays such as `input_reload_insns`, `output_reload_insns`, `reload_order`, `reload_spill_index`, `reload_reg_rtx_for_input`, and `reload_reg_rtx_for_output`, then updates global reload inheritance state.

## Control Flow

The first block emits generated reload insn chains around the original instruction in a strict order. Before the original instruction it emits other input-address reloads, other input reloads, each operand's input-address and input reloads, then operand-address reload groups. After the original instruction it emits each operand's output-address, output reload, and other-output reload chains. This order preserves dependencies between address reloads, operand reloads, and final stores.

After emission, the code loops through `reload_order`. For each reload with an allocated spill register, it first invalidates stale stores to a pseudo when a non-inherited input reload reloads that pseudo and no output reload will rewrite it. It then checks whether each hard register in a multi-register reload reaches the end of the instruction; live-to-end parts invalidate `reg_reloaded_valid`.

The bookkeeping then tries two equivalence cases. For output reloads, if the output reload register reaches the end, it records that the reload register now contains the output pseudo or hard-register piece, updates `spill_reg_store`, `spill_reg_stored_to`, `reg_last_reload_reg`, `reg_reloaded_contents`, `reg_reloaded_insn`, and `reg_reloaded_valid`, and handles piecemeal inheritance for multi-register hard-register values. For input reloads with no output reload for the same register and no set of the reload register in the current pattern, it records the reload register as containing the input value, clears inherited store state when needed, and similarly handles piecemeal hard-register inheritance.

A separate path handles output reloads that did not use a spill register (`i < 0`) but still wrote a register or memory-backed output. It calls `forget_old_reloads_1` for a clobbered reload register when necessary, clears `reg_last_reload_reg` for hard outputs, and for pseudo outputs tries to identify a hard source register plus a store instruction so the output reload may later be deleted. It records death-note-derived `reg_reloaded_died` state and sets `reg_is_output_reload` and `reg_has_output_reload` to protect the new inheritance record from immediate invalidation. At the end, `reg_reloaded_dead` is ORed with `reg_reloaded_died`.

`emit_insn_if_valid_for_reload_1` uses speculative emission as validation. It emits, recognizes, extracts, and strictly constrains operands; failed attempts are removed with `delete_insns_since(last)`. `emit_insn_if_valid_for_reload` uses that validator first on the supplied pattern, then optionally on a flags-clobbering `PARALLEL`.

`gen_reload` chooses among several emission strategies. It strips paradoxical subregs when possible. For reloads of `PLUS`, it replaces subexpressions with known reload replacements, swaps operands for two-address add constraints when the second operand is already `out`, and tries a single strict `SET`. If that fails, it selects an operand to move to `out`, emits a recursive reload for it, emits or tries an add, attaches `REG_EQUIV` notes, and has a last fallback that reloads the other operand before adding. For hard-register to hard-register moves requiring secondary memory, it recursively reloads through `get_secondary_mem`. For unary operations into a register, it first tries a direct set, then reloads the inner operand into an appropriately moded view of the output register and emits the unary operation from that register. Simple objects and subregs use `gen_move_insn`; label references are marked with `mark_jump_label`. Address reloads prefer target hook `gen_reload_load_address` when available; otherwise the function emits a raw set.

`delete_output_reload` is conservative. It first rejects already-deleted output reloads and reloads whose pseudo occurs in the current instruction more times than inherited reloads account for. It counts occurrences in `PATTERN(insn)`, call function usage, the eliminated equivalent memory location, and alternate equivalent memory locations. It then scans from the old output reload to the current instruction, refusing to cross a basic-block note and refusing intervening real references except for front-of-insn `USE` patterns already accounted for. If deletion is allowed, it clears spill store metadata. In a narrow debug-info-improving case where a pseudo has one set, one death, and is local to an allocatable block, it may delete all dead stores to that pseudo and remap the pseudo to the new reload register using `reg_renumber`, `ira_mark_allocation_change`, and `alter_reg`; otherwise it deletes only the output reload plus related address reloads.

`delete_address_reloads` first inspects a single set in the dead instruction and, when the destination is memory, recursively walks the address expression to delete reload-register producers. It also recognizes a deleted store from a reloaded post-inc/post-dec expression by checking adjacent previous and next single-set adds that adjust the same destination by opposite constants, then deletes both related adjustment insns.

`delete_address_reloads_1` recursively descends non-register RTX operands. For reload registers, it scans backward to find the producer, aborting across labels, jumps, earlier non-reload UIDs, references before sets, non-single-set producers, or producers whose destination is not the same register. It then scans forward when the dead instruction does not itself set the destination, ensuring the reload register is not referenced later, inherited by the current instruction, or overridden by the current reload set. If safe, it recursively deletes address reloads feeding the producer, invalidates `reg_reloaded_contents[REGNO(dst)]`, and deletes the producer.

`inc_for_reload` chooses pre/post behavior based on the auto-inc RTX code. It invalidates `reg_last_reload_reg` for the incremented location, extracts either the modify amount or a signed constant increment, and for post-increment first copies the original value into the reload register. If the input is the auto-inc expression itself, it tries to directly emit and validate `incloc = incloc + inc`; on success it copies the pre-incremented value to the reload register for pre-increment cases. If direct increment is invalid, pre-increment copies to the reload register, adds there, and stores back. Post-increment increments the copied reload register, stores the incremented value back, then restores the reload register to the original value by adding the negated constant or subtracting the non-constant increment.

## State

This chunk updates reload inheritance and spill-store state shared across the pass:

- `spill_reg_store[]` records the instruction that stores a value from a spill/reload register.
- `spill_reg_stored_to[]` records the pseudo or hard register stored by that spill register.
- `reg_last_reload_reg[]` maps a pseudo or hard register number to the hard reload register currently known to contain its value.
- `reg_reloaded_contents[]` maps a hard reload register to the pseudo or hard-register piece it contains, or `-1` after invalidation.
- `reg_reloaded_insn[]` records the instruction associated with a reload-register value.
- `reg_reloaded_valid`, `reg_reloaded_dead`, `reg_reloaded_died`, and `reg_is_output_reload` are hard-register bitmaps tracking validity, death, and output-reload origin.
- `reg_has_output_reload` is a regset used to avoid treating input reloads as reusable when an output reload for the same pseudo is pending.
- `new_spill_reg_store[]` provides freshly discovered store instructions from earlier emission logic.
- `reload_inherited[]`, `reload_override_in[]`, `reload_spill_index[]`, and `reload_order[]` drive the per-reload decisions.

The helper routines mutate the current RTL instruction stream. Speculative validation relies on `get_last_insn()` and `delete_insns_since(last)` to restore the stream on failed attempts. Deletion helpers mutate existing reload-related instructions via `delete_insn` and `delete_related_insns`.

`delete_output_reload` can also alter allocation/debug state by assigning `reg_renumber[REGNO(reg)]`, notifying IRA with `ira_mark_allocation_change` when `ira_conflicts_p`, and calling `alter_reg` to drop the old pseudo stack slot.

## Dependencies

The chunk depends heavily on GCC RTL APIs and reload globals defined elsewhere in `reload1.cc` and other GCC backend modules:

- RTL predicates and accessors: `REG_P`, `MEM_P`, `OBJECT_P`, `UNARY_P`, `SUBREG`, `GET_CODE`, `GET_MODE`, `XEXP`, `XVECEXP`, `REGNO`, `END_REGNO`, `REG_NREGS`, `PATTERN`, `single_set`, `SET_SRC`, `SET_DEST`.
- Instruction stream mutation and recognition: `emit_insn`, `emit_insn_before`, `emit_insn_after`, `delete_insn`, `delete_insns_since`, `delete_related_insns`, `recog_memoized`, `extract_insn`, `constrain_operands`, `get_enabled_alternatives`.
- RTL generation: `gen_rtx_SET`, `gen_rtx_PLUS`, `gen_rtx_PARALLEL`, `gen_rtvec`, `gen_move_insn`, `gen_add2_insn`, `gen_sub2_insn`, `gen_int_mode`, `gen_hard_reg_clobber`.
- Reload-specific helpers from other chunks: `do_input_reload`, `do_output_reload`, `reload_reg_reaches_end_p`, `reload_reg_rtx_reaches_end_p`, `inherit_piecemeal_p`, `forget_old_reloads_1`, `find_replacement`, `strip_paradoxical_subreg`, `replaced_subreg`, `get_secondary_mem`, and likely the declarations for the deletion helpers before use.
- Register liveness/reference helpers: `reg_set_p`, `reg_referenced_p`, `refers_to_regno_p`, `reg_mentioned_p`, `count_occurrences`, `find_regno_note`.
- Register equivalence and allocation data: `reg_equiv_memory_loc`, `reg_equiv_alt_mem_list`, `eliminate_regs`, `REG_N_DEATHS`, `REG_N_SETS`, `REG_BASIC_BLOCK`, `NUM_FIXED_BLOCKS`, `reg_renumber`, and IRA conflict hooks.
- Target hooks and machine descriptions: `targetm.flags_regnum`, `targetm.have_reload_load_address`, `targetm.gen_reload_load_address`, `targetm.secondary_memory_needed`, `optab_handler(add_optab, mode)`, `insn_operand_matches`, `REGNO_REG_CLASS`, and `hard_regno_nregs`.

## Risks And Edge Cases

The inheritance bookkeeping is sensitive to multi-register values. It only records piece-by-piece equivalences when source and reload register groups have matching sizes and `inherit_piecemeal_p` approves; otherwise it clears companion `reg_last_reload_reg` entries to avoid incorrectly reusing partial hard-register values.

Auto-increment and auto-modify reloads are fragile. Output equivalence intentionally excludes `PRE_MODIFY` and `POST_MODIFY`, while `inc_for_reload` handles them separately. Post-increment reloads must update the original location before the current instruction while leaving `reloadreg` holding the original value for the instruction itself.

Speculative instruction validation mutates the instruction stream and then rolls it back. Any missing rollback path or note side effect could leave invalid RTL behind. The recursive flags-clobber retry in `emit_insn_if_valid_for_reload` also assumes adding one flags clobber is sufficient and that non-`SET` patterns should not be retried.

`gen_reload` uses recursive reload generation for secondary-memory moves, two-insn add fallbacks, and unary fallback paths. Incorrect mode rewriting around `get_secondary_mem`, paradoxical subregs, or same-register add operands can produce invalid reload insns that the reload pass will not process again.

`delete_output_reload` deliberately accepts possible debug-info inaccuracies when optimizing, but only after rechecking occurrences and local control-flow boundaries. The optimization is risky around alternate equivalent memory locations, call function usage, `USE` notes near the current instruction, and pseudo stack-slot removal.

Address-reload deletion is intentionally conservative but still depends on local instruction order and UIDs. It refuses to cross labels or jumps and requires the producer UID to be at or after `reload_first_uid`, preventing deletion of original program instructions. The forward scan contains an unresolved approximation for registers that might be allocated to pseudos later in the block when no reload needs their class.

Death-note handling in output reload bookkeeping checks both the current instruction and the store instruction because note movement depends on `PRESERVE_DEATH_INFO_REGNO_P`. Incorrect death detection could mark `reg_reloaded_died` wrongly and cause inheritance state to be considered dead or live at the wrong time.

## Unresolved Cross-Chunk References

The enclosing reload-emission routine starts before line 8023. Earlier lines are needed for the construction of the per-type reload instruction lists, initialization of `new_spill_reg_store`, setting of `reg_has_output_reload`, and the calls to `do_input_reload` and `do_output_reload` whose results are emitted at the start of this chunk.

Definitions and invariants for most reload globals are outside this chunk, including `rld`, `n_reloads`, `reload_n_operands`, `reload_order`, `reload_spill_index`, `reload_inherited`, `reload_override_in`, `reload_first_uid`, and the spill-register state arrays.

The implementation bodies of `do_input_reload`, `do_output_reload`, `reload_reg_reaches_end_p`, `reload_reg_rtx_reaches_end_p`, `inherit_piecemeal_p`, `forget_old_reloads_1`, `find_replacement`, `strip_paradoxical_subreg`, `replaced_subreg`, and `get_secondary_mem` are not visible here, so the exact criteria for creating reload insns and deciding end-of-insn reachability must be reconciled with other chunks.

Subsequent lines after 9099 are needed to see how `inc_for_reload` is called, how generated auto-inc sequences are integrated with normal input/output reloads, and whether additional helper routines update or consume the state invalidated here.

The chunk references target hooks, optabs, IRA state, register equivalence tables, and RTL recognition machinery whose contracts live outside `reload1.cc`; final per-file research should connect these local helpers to the broader GCC backend reload and instruction-recognition pipeline.


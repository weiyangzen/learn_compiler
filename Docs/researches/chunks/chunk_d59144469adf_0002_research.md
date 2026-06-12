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

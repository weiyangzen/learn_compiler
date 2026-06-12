# Chunk Research: chunk_9fed8b3c1ca2_0002

Source path: `sources/gcc/gcc/combine.cc`
Line range: 7805-15280

## Scope

This chunk covers the middle and end of GCC's RTL combine pass implementation. It begins inside the tail of `make_extraction`, continues through the core RTL simplification helpers used by combine, records and validates local value/liveness state, redistributes notes and log links after combinations, and ends with the `combine` RTL pass registration.

The visible code is mostly helper-level infrastructure rather than the top-level combine search itself. It includes bitfield/extraction canonicalization, needed-bit propagation, shift and comparison simplification, instruction recognition retry logic, last-value tracking, dead-note movement, note/link distribution, and `rest_of_handle_combine`.

## APIs And Entry Points

Important functions and externally visible hooks in this chunk include:

- `make_compound_operation` and `make_compound_operation_int`: recursively rewrite RTL into canonical compound operations such as `ZERO_EXTRACT`, `SIGN_EXTRACT`, `ZERO_EXTEND`, and `SIGN_EXTEND`, while preserving address/comparison context through `in_code`.
- `force_to_mode` and `force_int_to_mode`: simplify an expression when only a target mode and bit mask are significant, often deleting redundant subexpressions or narrowing operations.
- `simplify_shift_const`, `simplify_shift_const_1`, `merge_outer_ops`, and `try_widen_shift_mode`: fold nested shifts, rotates, masks, arithmetic/logical outer operations, and mode changes.
- `simplify_and_const_int` and `simplify_and_const_int_1`: simplify `AND` with constants by using known nonzero bits, distributing masks, and preserving explicit masks where required.
- `if_then_else_cond` and `known_cond`: detect expressions that are conditional values and simplify expressions under a known comparison condition.
- `make_field_assignment`: rewrite common `AND`/`IOR`/`XOR` update forms into bitfield assignments with `ZERO_EXTRACT` or `STRICT_LOW_PART` destinations.
- `apply_distributive_law` and `distribute_and_simplify_rtx`: move between factored and distributed arithmetic/logical forms when this exposes cheaper or recognizable RTL.
- `recog_for_combine` and `recog_for_combine_1`: recognize proposed combined instruction patterns, adjust clobbers, reject hard-register-constrained or target-rejected patterns, and retry with zero-extension/extraction lowered to `AND`/`LSHIFTRT` forms.
- `gen_lowpart_for_combine` and `gen_lowpart_for_combine_no_emit`: combine-specific lowpart generation that returns a rejectable `CLOBBER` or `NULL_RTX` instead of emitting new pseudos.
- `simplify_compare_const` and `simplify_comparison`: canonicalize comparisons, especially comparisons against constants or zero, and exploit known bit/sign information.
- `record_value_for_reg`, `record_dead_and_set_regs`, `get_last_value`, and related helpers: maintain per-register last-value, nonzero-bit, sign-bit-copy, truncation, death, and invalidation state.
- `remove_death`, `move_deaths`, `distribute_notes`, and `distribute_links`: repair `REG_DEAD`, `REG_UNUSED`, EH/call/label notes, and `LOG_LINKS` after insns are merged or deleted.
- `make_more_copies`, `rest_of_handle_combine`, `pass_combine`, and `make_pass_combine`: prepare dataflow, run `combine_instructions`, optionally rebuild jump labels, and register the RTL pass.

The chunk also exposes the non-static `extended_count`, `remove_death`, global `rtx reg_dead_reg`, and pass factory `make_pass_combine`.

## Control Flow

The transformation flow is bottom-up and retry-oriented. `make_compound_operation` selects the context for recursive operands, delegates scalar integer cases to `make_compound_operation_int`, then recursively rewrites expression operands according to RTL format descriptors. Integer-specific cases recognize masks over shifts, rotated fields, `SUBREG`/`LSHIFTRT` combinations, sign/zero extraction opportunities, and target-specific shift availability.

Mask and mode simplification flows through `force_to_mode`. It first ignores unsafe or mode-less expressions such as calls, asm operands, and `CLOBBER`s, computes significant bits using `nonzero_bits`, strips irrelevant `SUBREG`s, then delegates scalar integer work to `force_int_to_mode`. The integer helper refines masks through arithmetic, logical operations, shifts, rotates, `NEG`, `NOT`, and conditional expressions, while using `gen_lowpart_or_truncate` to preserve the requested mode.

Shift simplification in `simplify_shift_const_1` repeatedly peels and rewrites nested forms. It normalizes `ROTATERT` to `ROTATE`, widens modes only when known safe, folds nested shifts and masks, moves compatible logical/arithmetic outer operations into `outer_op`/`outer_const`, and finally rebuilds the shifted expression plus any queued outer operation.

Recognition uses a staged fallback. `recog_for_combine_1` temporarily installs a candidate pattern on the insn, calls `recog`, optionally strips clobbers, adds required clobbers only if they are dead at the insn, and asks target hooks whether the result is acceptable. `recog_for_combine` retries failed non-asm patterns by forcing constants into the constant pool or lowering zero extracts/extensions into simpler RTL, undoing the changes if recognition still fails.

State maintenance occurs during the main combine scan outside this chunk and through the helper calls visible here. `record_dead_and_set_regs` processes notes, calls, stores, and clobbers after each insn. `get_last_value` returns a recorded value only if the register value is valid for the current extended basic block or is a single-set pseudo known not to be live at entry. `get_last_value_validate` recursively rejects or replaces stale registers and memory references.

After a successful combine, note/link repair is conservative. `move_deaths` removes death notes from old locations and queues them for redistribution. `distribute_notes` places or drops each note type according to its semantics, sometimes deleting dead setter insns and recursively redistributing their notes/links. `distribute_links` scans forward from the defining insn or supplied start point to attach each `LOG_LINK` to the next use, stopping at overwrites, block boundaries, or a scan limit.

The pass driver is straightforward: `rest_of_handle_combine` inserts extra pseudo copies after hard-reg-to-pseudo copies, configures dataflow and note analysis, initializes register set/reference statistics, runs `combine_instructions`, rebuilds jump labels and cleans CFG if combine converted indirect jumps into direct jumps, then frees regstat state.

## State And Invariants

Key state tracked or consumed in this chunk includes:

- `reg_stat[]` fields such as `last_set`, `last_set_value`, `last_set_mode`, `last_set_nonzero_bits`, `last_set_sign_bit_copies`, `last_set_invalid`, `last_set_label`, `last_set_table_tick`, `last_death`, `truncated_to_mode`, and `truncation_label`.
- Combine scan state from surrounding chunks: `label_tick`, `label_tick_ebb_start`, `subst_low_luid`, `mem_last_set`, `last_call_luid`, `this_basic_block`, `i2`, `i2mod`, `i2mod_old_rhs`, `i2mod_new_rhs`, `added_notes_insn`, and `added_links_insn`.
- Dataflow and liveness state from DF: `DF_INSN_LUID`, `DF_LR_IN`, `df_get_live_in`, `REG_N_SETS`, `reg_n_sets_max`, `LOG_LINKS`, and `REG_NOTES`.
- Target and mode invariants: `BITS_BIG_ENDIAN`, `BYTES_BIG_ENDIAN`, `WORD_REGISTER_OPERATIONS`, `TRULY_NOOP_TRUNCATION_MODES_P`, `LOAD_EXTEND_OP`, `STORE_FLAG_VALUE`, `SHIFT_COUNT_TRUNCATED`, `have_insn_for`, `targetm.legitimate_combined_insn`, and `target_canonicalize_comparison`.
- Safety markers: invalid transformed RTL is often represented as `(clobber (const_int 0))`; recognition failure and undo markers are used to keep speculative rewrites local.

Several invariants recur throughout the chunk. Transformations must not change the meaning of undefined or target-defined high bits. Memory rewrites avoid volatile memory and mode-dependent addresses. Right shifts and rotates are not freely widened unless known high bits, masks, or sign copies make widening equivalent. Comparisons are only narrowed or widened when known zero/sign extension properties keep operands comparable. New clobbers are accepted only if their registers are dead. Call, EH, label, and argument-size notes must stay attached to semantically valid insns.

## Dependencies

This chunk depends on the earlier parts of `combine.cc` for the actual combine search loop and many globals. Visible helpers call or refer to functions and state defined outside this range, including `combine_instructions`, `make_extraction`'s start, `expand_compound_operation`, `nonzero_bits`, `num_sign_bit_copies`, `subst`, `try_combine`, `can_change_dest_mode`, and target-specific recognition and costing hooks.

It also depends broadly on GCC RTL infrastructure:

- RTL constructors and inspectors such as `gen_rtx_*`, `XEXP`, `XVECEXP`, `GET_CODE`, `GET_MODE`, `GET_RTX_FORMAT`, `REG_P`, `MEM_P`, `SUBREG_*`, `CONST_INT_P`, and `COMPARISON_P`.
- Simplification and cost helpers such as `simplify_gen_*`, `simplify_*_operation`, `set_src_cost`, `rtx_equal_p`, `gen_lowpart`, `adjust_address_nv`, and `force_const_mem`.
- Dataflow, CFG, and pass-manager APIs such as `df_set_flags`, `df_note_add_problem`, `df_analyze`, `df_insn_rescan`, `cleanup_cfg`, `rebuild_jump_labels`, `pass_data`, and `rtl_opt_pass`.
- Register, ABI, and target data such as hard-register sets, fixed/global registers, callee clobbers, `regno_reg_rtx`, `reg_raw_mode`, and machine modes.

## Risks

The main correctness risk is semantic drift in bit-level rewrites. Many optimizations rely on exact relationships between mode precision, host integer width, endian conventions, sign extension, zero extension, subreg layout, and target shift semantics. A condition that is too permissive can silently miscompile code.

Memory transformations are fragile because combine lacks alias precision in this local state. The code assumes any intervening store can invalidate non-readonly memory and avoids volatile or mode-dependent addresses in address adjustments. Weakening these checks risks reusing stale memory values or forming invalid memory references.

Register liveness and note repair are also high risk. Incorrect `REG_DEAD`, `REG_UNUSED`, call, EH, label, or `REG_INC` placement can break later passes even when the transformed instruction itself recognizes. Multi-register hard registers and partial bitfield writes need special handling because a death or unused note for one register can imply or conflict with neighboring hard registers.

Recognition retries can create target-specific hazards. The code explicitly rejects hard-register constraints in combined insns and consults `targetm.legitimate_combined_insn`; bypassing either would allow combine to introduce register-allocation conflicts or patterns that the backend cannot safely support.

The last-value cache is intentionally conservative. Reusing values across labels, calls, stores, or later definitions is guarded by label ticks, local instruction UIDs, single-set pseudo checks, and recursive validation. Missing invalidation can create wrong substitutions; excessive invalidation can miss optimizations but is safer.

## Unresolved Cross-Chunk References

- The chunk starts inside the final portion of `make_extraction`; its parameters, early filtering, and setup of `inner`, `mode`, `pos`, `len`, and related modes are defined before line 7805.
- The main combine loop, substitution logic, and callers that decide when these helpers run are outside this range. In particular, `combine_instructions`, `try_combine`, and the definitions of `i2`, `i2mod`, `subst_low_luid`, `this_basic_block`, and note/link bookkeeping globals are not fully visible here.
- Several simplification callbacks rely on `nonzero_bits`, `num_sign_bit_copies`, `expand_compound_operation`, and related combine-aware hooks whose primary implementations or registrations are outside this chunk.
- `distribute_notes` references note placement assumptions from `try_combine`, especially EH-region handling, but the prerequisite checks are not in this range.
- `pass_combine` only shows pass registration and execution; scheduling of the pass in GCC's pass pipeline is outside this file range.

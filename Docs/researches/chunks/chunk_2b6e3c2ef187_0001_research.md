# Chunk Research: chunk_2b6e3c2ef187_0001

Source path: `sources/gcc/gcc/lra-constraints.cc`  
Line range: 1-7838

## Scope and Role

This chunk covers almost all of GCC LRA's constraint, reload, inheritance, and split machinery. It starts with the file prologue and global pass state, defines equivalence substitution support, input reload reuse, alternative selection, address and subreg reload generation, the main constraint pass entry point, invariant/inheritance state, the inheritance/split pass, and the beginning of the undo pass.

The visible implementation is responsible for transforming RTL so that insns satisfy target constraints after IRA allocation. It chooses viable machine-description alternatives, creates reload pseudos and reload insns, substitutes profitable equivalences, reloads invalid addresses and subregs, performs secondary memory reload handling, and then tries to improve or shorten reload live ranges by inheritance and splitting in extended basic blocks. The chunk ends inside `remove_inheritance_pseudos`, so the final restoration logic, optional-reload undo, and `lra_undo_inheritance` entry point continue outside this requested range.

## Visible APIs and Entry Points

- Equivalence lifecycle and query APIs:
  - `lra_init_equiv` expands IRA equivalence tables and copies equivalence RTL before transformations can mutate shared structures.
  - `lra_finish_equiv` frees the pointer-equivalence set.
  - `lra_pointer_equiv_set_add` and `lra_pointer_equiv_set_in` track substituted equivalence RTL that preserves pointer provenance from original pseudos.
- Constraint/reload APIs:
  - `extract_mem_from_operand` unwraps nested unary RTX wrappers to find the real `MEM` for special memory constraints.
  - `lra_constraint_offset` computes the hard-register offset used when matching operands of different modes on big-endian scalar integer registers.
  - `lra_constrain_insn` checks whether one insn satisfies all constraints without applying permanent transformations.
  - `lra_constraints` is the main local constraint pass entry point and returns whether RTL changed.
  - `lra_constraints_init` and `lra_constraints_finish` initialize and release invariant-table state used by later inheritance.
- Inheritance/split APIs:
  - `lra_copy_reg_equiv` copies equivalence metadata from an original pseudo to a split/save pseudo when the new pseudo is always equal to the original.
  - `spill_hard_reg_in_range` tries to split a conflicting hard register across a bounded insn range.
  - `lra_inheritance` is the pass entry point for reload inheritance, live-range splitting, invariant inheritance, and caller-save style splitting.
- Undo pass APIs started in this chunk:
  - `fix_bb_live_info`, `get_regno`, `delete_move_and_clobber`, and the first part of `remove_inheritance_pseudos` are visible.
  - `remove_inheritance_pseudos` is incomplete at line 7838.

Most other functions in this chunk are file-local helpers that operate through the current-insn globals `curr_insn`, `curr_id`, `curr_static_id`, and `curr_operand_mode`.

## Core State and Data Structures

- Current constraint context:
  - `curr_insn`, `curr_insn_set`, `curr_bb`, `curr_id`, `curr_static_id`, `curr_operand_mode`, and `original_subreg_reg_mode` hold the active insn, recog data, operand modes, and special subreg-equivalence mode recovery data.
  - `bb_reload_num`, `new_regno_start`, and `new_insn_uid_start` separate old pseudos/insns from reload pseudos/insns created during the current constraint pass.
  - `first_call_insn` is set during `inherit_in_ebb` to help place saves before the first call in a multi-BB EBB.
- Register-class and constraint result state:
  - `goal_alt`, `goal_alt_exclude_start_hard_regs`, `goal_alt_win`, `goal_alt_match_win`, `goal_alt_offmemok`, `goal_alt_matches`, `goal_alt_dont_inherit_ops`, `goal_reuse_alt_p`, `goal_alt_swapped`, `goal_alt_number`, and `goal_alt_out_sp_reload_p` store the chosen alternative and reload plan from `process_alt_operands`.
  - `best_losers`, `best_overall`, `best_reload_nregs`, and `best_reload_sum` score alternatives by reload count, rejection cost, hard-register pressure, and likely inheritance opportunities.
  - `no_input_reloads_p` and `no_output_reloads_p` constrain alternative choice for cases such as calls and secondary-memory rewrites.
- Input reload reuse:
  - `input_reload` records whether a reload came from matching operands or early clobber, the original input RTL, and the reload pseudo.
  - `curr_insn_input_reloads` deduplicates same-value input reloads within one insn when side effects and mode/subreg constraints allow it.
- Equivalence state:
  - `pointer_equiv_set` tracks equivalence RTX values derived from pointer pseudos.
  - The code reads and mutates `ira_reg_equiv`, especially `defined_p`, `profitable_p`, `memory`, `constant`, `invariant`, `caller_save_p`, and `init_insns`.
- Inheritance/split state:
  - `lra_invariant`, `invariants`, `invariants_pool`, and `invariant_table` intern invariant RTL expressions used by invariant inheritance.
  - `usage_insns` maps regnos to the next use chain in the current EBB, with `reloads_num`, `calls_num`, and `after_p` metadata.
  - `check_only_regs`, `invalid_invariant_regs`, `ebb_global_regs`, `live_regs`, and `temp_bitmap` bound live-info repair and invariant validity checks.
  - `full_and_partial_call_clobbers`, `last_call_for_abi`, and `calls_num` track call-clobber effects across the backward EBB walk.
  - `to_inherit` temporarily records inheritance candidates before mutating current insn data.
- External LRA/IRA bitmaps and arrays are central: `lra_optional_reload_pseudos`, `lra_subreg_reload_pseudos`, `lra_inheritance_pseudos`, `lra_split_regs`, `lra_postponed_insns`, `lra_reg_info`, `reg_renumber`, and `regno_reg_rtx`.

## Constraint Pass Control Flow

`lra_constraints` drives the local pass:

1. Increments `lra_constraint_iter`, sets pass boundaries for new insns and regs, marks hard registers live for target stack-size calculations, and runs register elimination.
2. Validates and prunes IRA equivalences. Equivalences are disabled when they contain unsafe pseudos after earlier transformations, span multiple blocks in a hard-to-update way, reference deleted init insns, contain dying RHS pseudos, would access beyond equivalent memory through paradoxical subregs, or conflict with PIC-specific constraints.
3. Updates all equivalence RTL via `update_equiv`, pushes insns requiring equivalence substitution, then processes the LRA insn stack until empty.
4. For debug insns, substitutes equivalences into locations and updates reg info.
5. For normal insns, removes dead equivalence init insns when a pseudo can be replaced by a non-changing equivalent value, then initializes per-insn reload state and calls `curr_insn_transform`.
6. Tries `combine_reload_insn` when a newly generated reload immediately precedes the original insn and a secondary-memory load can be folded into the original insn without reintroducing constraints.
7. Enforces `MAX_RELOAD_INSNS_NUMBER` to catch constraint-pass cycling.

`curr_insn_transform` is the main per-insn transformer:

1. Fast-paths simple register moves whose target move cost guarantees no reloads.
2. Initializes reload restrictions, detects calls as no-output-reload contexts, and returns quickly for insns with no constrained operands.
3. On transforming runs, substitutes profitable equivalences into operands and simplifies or reloads problematic subregs before address processing.
4. Skips postponed asm reload insns after equivalence substitution but before new reload generation.
5. Calls `process_address` for address operand repair before alternative selection.
6. Handles special move cases through `check_and_process_move`, including target secondary reload patterns and secondary memory requirements.
7. Calls `process_alt_operands`, optionally tries commutative operand swapping, diagnoses impossible constraints or asm constraint inconsistency, and records/reuses the chosen alternative.
8. Forces constants to memory where necessary, narrows reload pseudo classes, creates reload pseudos and before/after moves, handles matched operands via `match_reload`, handles secondary memory moves, and marks optional reload pseudos for possible later removal.
9. Updates duplicates, insn reg info, asm reload count, stack-pointer offset ownership for SP output reloads, and postpones asm reload insns.
10. Inserts generated reload insns through `lra_process_new_insns`, with a small pressure-reduction reorder for constant reloads.

`lra_constrain_insn` reuses `curr_insn_transform(true)` in check-only mode. It saves and restores the current new-reg/new-insn boundaries so the check does not disturb an active pass.

## Alternative Selection and Reload Generation

`process_alt_operands` scans all preferred alternatives, or a reused alternative when available, and evaluates each operand constraint in context. Important behavior includes:

- Supports matching constraints, `g`, explicit hard-register constraints, register classes, integer constants, memory and relaxed memory constraints, address constraints, fixed-form constraints, and special memory constraints.
- Uses `get_hard_regno`, `in_class_p`, target register filters, eliminated hard regs, and reload pseudo class narrowing to decide whether operands already satisfy a constraint.
- Scores alternatives with `losers`, `addr_losers`, static and dynamic rejection costs, reload hard-register counts, reload distance sums, small-register-class pressure, secondary-memory penalties, output reload penalties, spill-to-memory penalties, and anti-cycling penalties for move-like reloads.
- Handles early clobber conflicts after the first operand pass. Conflicting operands may be forced to reload, and explicit hard-register asm conflicts can force failure for proper diagnostics.
- Prefers all-win alternatives and breaks early when no class-changing refinement is needed.
- Stores the best alternative into the `goal_alt*` globals used by `curr_insn_transform`.

`get_reload_reg` either creates a reload pseudo or reuses/refines an existing one. Output reloads can reuse reload pseudos created during this constraint pass or former scratch pseudos if class constraints and excluded hard-register sets allow it. Input reloads are reused when the original input RTL is equal, not side-effecting, not matching/early-clobber restricted, has a compatible mode or subreg form, and can share start hard-register possibilities.

`match_reload` creates coordinated reloads for matching operands. It handles unequal modes, partial subregs, big-endian lowpart offsets, early clobber, output conflicts, strict low parts, and copies back outputs unless unused or scratch-like. It also adds matching input reloads to the per-insn reuse table so subsequent reloads can share values correctly.

## Address, Subreg, and Secondary Reload Handling

Address validation is layered:

- `valid_address_p(mode, addr, as)` delegates to `GO_IF_LEGITIMATE_ADDRESS` or `targetm.addr_space.legitimate_address_p`.
- `address_eliminator` temporarily performs register elimination inside decomposed base/index terms for address or special constraint checks and restores the original RTX afterward.
- `satisfies_memory_constraint_p` and `satisfies_address_constraint_p` evaluate extra target constraints after temporary elimination.
- `process_address_1` decomposes memory or LEA-style address operands, applies equivalence substitution to base/index registers, reloads base and index regs into legal classes, and then fixes invalid addresses by materializing absolute/symbolic addresses, splitting base-plus-displacement, using target displacement legitimization, reloading displacements, or reloading scaled index parts.
- `process_address` repeats `process_address_1` up to ten times, then fatal-errors if an address cannot be reloaded.
- `emit_inc` uses a custom `address_reload_context` for auto-increment and auto-decrement address reloads.

Subreg handling in `simplify_operand_subreg` is a major correctness area:

- `SUBREG` of memory can be simplified when address validity, mode sizes, word-register operation rules, and unaligned-access cost allow it.
- Slow or invalid memory subregs are reloaded through inner and outer modes, with new pseudos marked in `lra_subreg_reload_pseudos`.
- Hard-register subregs are altered directly when legal.
- Constant subregs are simplified or forced through constant memory for mixed scalar/non-scalar modes to avoid cycling through secondary reload memory.
- Pseudos assigned to hard regs are reloaded when the final hard reg cannot represent the requested subreg mode.
- Paradoxical subregs may get a wider reload pseudo when the assigned hard register cannot cover the outer mode or cannot be paired with an allocatable neighbor.

Secondary reload handling appears in two places:

- `check_and_process_move` handles simple register/memory moves requiring target secondary reload classes, secondary reload patterns, scratch regs, or secondary memory. It can insert a move before the current insn, rewrite the current source, or delete the current move when the secondary pattern itself performs the final operation.
- `curr_insn_transform` has a secondary-memory path for moves when normal alternatives cannot avoid `targetm.secondary_memory_needed`. It creates a `NO_REGS` pseudo used as memory, emits spill moves before or after, and may delete the original insn if the target-selected secondary mode differs.

## Inheritance and Split Control Flow

`lra_inheritance` forms EBBs by following likely fallthrough edges until labels, exit, or low-probability cutoffs. For each EBB it:

1. Initializes usage tracking, invariant tables, live/check bitmaps, and call-clobber state.
2. Calls `inherit_in_ebb` over the EBB from tail to head.
3. If transformations occurred, calls `update_ebb_live_info` to repair live-in/live-out and remove dead generated moves.

`inherit_in_ebb` performs a reverse walk:

- At BB boundaries, initializes usage information from live-out or edge-specific live sets and records insertion points.
- Recognizes reload loads (`reload_pseudo <- original_pseudo`), reload stores (`original_pseudo <- reload_pseudo`), and invariant loads (`reload_pseudo <- invariant`) as inheritance opportunities.
- Counts reloads in small register classes and tracks `potential_reload_hard_regs` when live hard regs overlap reload classes.
- For general insns, first processes definitions, collecting inheritance candidates and attempting splits for hard-reg or allocated-pseudo definitions. Definitions invalidate next-use chains.
- Then processes call clobbers, including a `REG_RETURNED` optimization that restores a call argument pseudo from the call result instead of saving/restoring around the call.
- Finally processes uses, trying inheritance for spilled pseudos and splitting for hard regs or allocated pseudos when register pressure and reload counts justify it.
- Invalidates invariant candidates whenever non-input regs are defined or clobbered.
- At the start of each BB, performs remaining split opportunities for live-in regs.

`inherit_reload_reg` creates an inheritance pseudo for a spilled original pseudo when a future use can reuse the value. It rejects size-optimized functions, disjoint or non-uniform classes, and cases that would introduce secondary memory moves. It substitutes the new pseudo in the current and next-use insns, inserts one move before or after the current insn, marks restore metadata, and records the pseudo in `lra_inheritance_pseudos`.

`process_invariant_for_inheritance` interns invariant RHS expressions and, when a later reload of the same invariant exists, creates an inheritance pseudo from the current destination reload, rewrites the later reload to use it, and deletes the redundant later invariant reload.

`split_reg` creates a split or save pseudo for a hard register or allocated pseudo, emits save and restore moves around the chosen range, and records restore metadata in `lra_reg_info[new_regno].restore_rtx`. It chooses a split class that contains the current hard reg and avoids secondary memory moves, rejects unsupported hard-reg/mode combinations, copies equivalences when safe, and marks multi-register or hard-register splits for assignment-correctness checking. Caller-save style splits use `HARD_REGNO_CALLER_SAVE_MODE` and a `NO_REGS` save pseudo.

`need_for_split_p`, `choose_split_class`, `split_if_necessary`, and `spill_hard_reg_in_range` provide the splitting policy. Splitting is driven by small-class reload pressure, global pseudo live ranges, call clobbers, and conflicts with reload hard regs, with safeguards for eliminable/no-alloc/call-clobbered hard regs.

`update_ebb_live_info` walks the transformed EBB backward, updates live-in/live-out for only `check_only_regs`, accounts for hard-reg/static-reg metadata and call argument hard regs, and deletes dead moves defining newly introduced pseudos.

## Dependencies

- GCC RTL and recog subsystems: `rtx`, `rtx_insn`, `PATTERN`, `single_set`, `recog_memoized`, `constrain_operands`-style metadata, `lra_get_insn_recog_data`, duplicate operand locations, machine modes, subreg helpers, and RTX iteration.
- LRA internal APIs from `lra.h`/`lra-int.h`: pseudo creation, class changes, regno info updates, insn stack operations, reload insertion, live/assignment bitmaps, elimination, spill moves, substitution helpers, dump helpers, and deleted-insn handling.
- IRA state: allocation classes, hard-register class tables, prohibited/excluded hard regs per mode, `ira_reg_equiv`, class subset/union/intersection tables, former scratch tracking, and allocation results in `reg_renumber`.
- Dataflow and CFG: `df_get_live_in`, `df_get_live_out`, `BLOCK_FOR_INSN`, basic block iteration, successors, fallthrough edges, edge probabilities, and call ABI clobber data.
- Target hooks and machine descriptions: address legitimacy, register class constraints, register filters, preferred reload/output classes, secondary reload and secondary memory hooks, hard-register mode legality, displacement legitimization, move costs, `HAVE_lo_sum`, generated secondary reload functions, and address-base/index class hooks.
- Global compiler state: `cfun`, `flag_pic`, `pic_offset_table_rtx`, `reload_completed`, `WORD_REGISTER_OPERATIONS`, `Pmode`, `ptr_mode`, `stack_pointer_rtx`, `eliminable_regset`, `fixed_regs`, and dump/timevar infrastructure.

## Risks and Invariants

- The file relies heavily on mutable global current-insn state. Helpers such as `in_class_p`, `get_equiv_with_elimination`, `process_addr_reg`, and `curr_insn_transform` assume `curr_insn`, `curr_id`, and `curr_static_id` are already correct.
- Reload pseudo class refinement is intentionally conservative. Narrowing classes too aggressively, especially for reload moves, can make several reload pseudos for one insn impossible to allocate or cause LRA cycling.
- Address checks temporarily mutate decomposed address RTX through `address_eliminator`; all early returns must preserve RAII restoration semantics.
- `process_address` has a fixed ten-iteration bound and fatal-errors if address repair does not converge. Any new transformation must make progress.
- Equivalence substitution can invalidate live data, remove init insns, or introduce allocatable hard regs. The pass disables equivalences for many cases rather than trying expensive global live updates.
- `simplify_operand_subreg` has several target-sensitive guards around paradoxical subregs, memory alignment, `WORD_REGISTER_OPERATIONS`, frame-pointer simplification, and multi-register hard regs. Small changes risk wrong-code on endian, unaligned, or wide-mode targets.
- Early clobber and matching operands are interdependent. Alternative selection must account for hard-register overlap, asm user hard regs, dying inputs, output conflicts, and matched reload ownership.
- Secondary memory reloads can cycle if inheritance or alternative selection creates new moves that require secondary memory again. The code rejects inheritance that would introduce secondary memory moves and penalizes/rewrites moves carefully.
- Inheritance/splitting intentionally operates within EBBs and updates only selected live regs. Any introduced pseudo must be added to `check_only_regs`, assigned `restore_rtx`, and have reg info updated immediately.
- `usage_insns[regno].check` uses both a positive epoch and negated insn UID sentinel. Misinterpreting this field can incorrectly inherit across definitions.
- `split_reg` assumes save/restore sequences are at most one insn except for caller-save cases. Targets whose moves expand to multiple insns will reject splits, so later code must handle the unsplit case.
- The requested line range cuts through `remove_inheritance_pseudos`; at line 7838 it has just entered the loop that decides whether a reg occurrence should be restored or kept. The behavior for updating or pushing those partially restored insns is outside this chunk.

## Unresolved Cross-Chunk References

- Lines after 7838 complete `remove_inheritance_pseudos`, including the handling of `restored_regs_p`/`kept_regs_p` and return behavior for the undo transformation.
- The implementations of `undo_optional_reloads` and `lra_undo_inheritance` are outside the requested range, although the file-level comment and visible undo helpers show their intended role.
- Several APIs called here are implemented in other LRA files, including `lra_create_new_reg`, `lra_process_new_insns`, `lra_emit_move`, `lra_emit_add`, `lra_substitute_pseudo`, `lra_substitute_pseudo_within_insn`, `lra_update_insn_regno_info`, `lra_set_insn_deleted`, `lra_eliminate`, and live/assignment bookkeeping.
- Target-specific behavior for constraints, address legitimacy, secondary reload patterns, register filters, and displacement legitimization is delegated to machine descriptions and `targetm` hooks outside this file.
- The correctness of equivalence data depends on IRA setup in other files and on later assignment passes honoring `check_and_force_assignment_correctness_p`, `lra_inheritance_pseudos`, `lra_split_regs`, and restore metadata.
- The full interaction with later assignment, live-range conflict checking, final scratch restoration, and postreload cleanup is not visible in this chunk.

# Research: sources/gcc/gcc/cse.cc

## Purpose

`sources/gcc/gcc/cse.cc` implements GCC's local RTL common subexpression elimination pass. Its job is to scan RTL instructions, discover value equivalences inside an extended basic block (EBB), and replace later expressions with cheaper equivalent registers, constants, or related forms. The file also handles several closely-related cleanups: simplifying conditional and computed jumps, tracking constant and comparison facts, removing duplicate condition-code assignments in later passes, and deleting trivially dead RTL created by CSE.

The design is explicitly local rather than global. The file comment explains that merge points are treated conservatively: CSE "forgets" facts at labels and instead works on EBB-style paths. This keeps the implementation centered on fast incremental equivalence maintenance rather than a full dataflow meet problem.

## Important APIs And Data Structures

### Quantity tracking

The core register-value abstraction is the quantity table:

- `qty_table_elem`
  Tracks one abstract value number. Important fields are:
  - `first_reg` / `last_reg`: head and tail of the register chain currently holding the quantity.
  - `mode`: machine mode associated with the quantity.
  - `const_rtx` / `const_insn`: known constant or nearly-constant representative and the insn that established it.
  - `comparison_code`, `comparison_const`, `comparison_qty`: remembered comparison fact that was proven true.

- `qty_table`
  Indexed by quantity number. Created per processed EBB in `cse_extended_basic_block`.

- `reg_eqv_elem` and `reg_eqv_table`
  Doubly-linked per-register chain nodes for registers that currently share a quantity.

- `cse_reg_info`
  Per-register mutable state:
  - `reg_qty`: current quantity number.
  - `reg_tick`: incremented when the register changes.
  - `reg_in_table`: validity epoch for expressions mentioning the register.
  - `subreg_ticked`: tracks partial-register updates.
  - `timestamp`: lazy reinitialization guard tied to the current EBB run.

Macros such as `REG_QTY`, `REG_TICK`, `REG_IN_TABLE`, and `SUBREG_TICKED` make this state the main fast path for register equivalence reasoning.

### Expression table

General expressions are stored in a fixed-size hash table:

- `table_elt`
  Represents one RTL expression in the hash table.
  - `exp`: original expression.
  - `canon_exp`: alias-analysis-friendly canonical form used during invalidation.
  - `next_same_hash` / `prev_same_hash`: bucket chain.
  - `next_same_value` / `prev_same_value` / `first_same_value`: equivalence-class chain, ordered by increasing cost.
  - `related_value`: circular link for expressions related by additive constants.
  - `cost` / `regcost`: profitability ranking.
  - `in_memory`, `is_const`, `flag`, `mode`: invalidation and matching metadata.

- `table[HASH_SIZE]`
  The actual bucket array. `HASH_SIZE` is intentionally small (`1 << 5`) because this pass expects a modest active working set and scans the whole table often enough that oversized bucket arrays would hurt.

Supporting APIs include `lookup`, `insert`, `insert_with_costs`, `merge_equiv_classes`, `remove_from_table`, `rehash_using_reg`, `canon_hash`, `safe_hash`, `hash_rtx`, and `exp_equiv_p`.

### EBB path state

- `branch_path`
  Holds a single `basic_block` in a candidate path.

- `cse_basic_block_data`
  Stores:
  - `path`: sequence of basic blocks forming the EBB/path being optimized.
  - `path_size`
  - `nsets`: prescanned estimate of SET count used to size `qty_table`.

- `cse_ebb_live_in` / `cse_ebb_live_out`
  Boundary liveness bitmaps for the active path.

- `cse_visited_basic_blocks`
  Prevents reprocessing blocks while constructing paths from reverse completion order.

### Pass-level state

- `cse_cfg_altered`
  Set when RTL/CFG edits require cleanup.

- `cse_jumps_altered`
  Set when jump simplification should trigger jump optimization again.

- `recorded_label_ref`
  Set when CSE introduces a `LABEL_REF` lacking `REG_LABEL_OPERAND`, signaling that later jump processing must repair notes.

- `optimize_this_for_speed_p`
  Per-basic-block profitability flag used by cost modeling.

## Control Flow

### Pass entry points

This file defines three RTL passes:

- `pass_cse` / `rest_of_handle_cse`
  Main early CSE pass, exposed as pass name `cse1`.

- `pass_cse2` / `rest_of_handle_cse2`
  Second pass after loop optimizations, exposed as `cse2`. It reruns local CSE, performs fixed condition-code cleanup with `cse_condition_code_reg`, and then deletes trivially dead insns.

- `pass_cse_after_global_opts` / `rest_of_handle_cse_after_global_opts`
  A later local-only rerun named `cse_local`, temporarily disabling jump-following.

All three call `cse_main`, then decide whether to rebuild jump labels, purge dead edges, or run `cleanup_cfg`.

### `cse_main`

`cse_main` is the orchestration function. It:

1. Frees dominator info because the pass may invalidate it.
2. Runs dataflow setup via `df_set_flags`, `df_note_add_problem`, and `df_analyze`.
3. Scans registers with `reg_scan` and initializes register-side metadata with `init_cse_reg_info`.
4. Builds reverse completion order using `pre_and_rev_post_order_compute`.
5. Iterates blocks, constructing one or more CSE paths per starting block using `cse_find_path`.
6. Prescans each path with `cse_prescan_path` to estimate SET count.
7. Sizes `max_qty` from the number of sets and `MAX_RECOG_OPERANDS`.
8. Optionally dumps the path via `cse_dump_path`.
9. Processes the path with `cse_extended_basic_block`.
10. Tears down alias analysis and temporary storage, then returns a status code indicating whether jumps or CFG need follow-up cleanup.

### Path construction

`cse_find_path` is what makes this a local-EBB pass rather than a plain basic-block pass. Starting from one block, it grows a path through:

- single-successor edges, or
- conditional branches where the destination has a single predecessor.

It prefers following the branch edge first, then can revisit the same starting block with the fallthrough path. It avoids abnormal-call edges when nonlocal labels exist, respects `param_max_cse_path_length`, and uses `cse_visited_basic_blocks` to avoid duplicate processing after CFG mutations.

`cse_prescan_path` then counts SETs across the path, treating `PARALLEL` conservatively because inline asm or multi-set patterns can contain many SETs.

### Per-EBB execution

`cse_extended_basic_block` creates a fresh `qty_table`, resets local state with `new_basic_block`, pulls live-in/live-out bitmaps from DF, and scans each insn in each block on the path.

Important per-insn actions:

- Canonicalize `REG_EQUAL` notes first using `cse_process_note`.
- Run `cse_insn` on each real insn.
- Detect newly introduced `LABEL_REF`s via `check_for_label_ref`.
- Purge dead EH edges when exception metadata may have become stale.
- If path-following became invalid because a jump was rewritten, truncate the rest of the path and clear visited bits for the unprocessed tail.
- At conditional jumps, call `record_jump_equiv` for the actually followed successor so later comparisons can reuse known facts.

### `cse_insn`

`cse_insn` is the file's main transformation engine. Its structure is:

1. Record the current insn in `this_insn`.
2. Pre-invalidate clobbers with `invalidate_from_sets_and_clobbers`.
3. Extract SETs from the insn with `find_sets_in_insn`.
4. Canonicalize register uses with `canonicalize_insn`.
5. Interpret any `REG_EQUAL` note as an additional equivalence candidate.
6. For each SET:
   - Hash and classify the source.
   - Fold source expressions with `fold_rtx`.
   - Look up equivalent classes and constants in `table`.
   - Try richer reuse forms: related constants, wider-mode constants, widened loads, const anchors, `VEC_DUPLICATE`, and comparison-derived facts.
   - Compare costs and potentially rewrite the insn to a cheaper equivalent.
   - Record or synthesize `REG_EQUAL` notes for useful constants.
   - Compute destination hashes before recording effects.
   - Delete rewritten no-op sets or simplified jumps when possible.
7. Insert surviving source expressions and constants into the equivalence table.
8. Record destination addresses for memory invalidation tracking.
9. Handle call-side invalidation with `invalidate_memory` and `invalidate_for_call`.
10. Invalidate all destinations just written.
11. Repair register-reference validity with `remove_invalid_refs` and `mention_regs`.
12. Re-anchor `src_elt` pointers if earlier invalidation removed their current node.
13. Insert destinations into the proper equivalence classes, including quantity chains for registers.
14. Try `try_back_substitute_reg` for profitable one-set register copies.

This function is where correctness and profitability interact most heavily: it does not merely substitute identical expressions, it actively chooses among equivalent forms based on cost and legality.

### Invalidation and canonical matching

The pass relies on aggressive invalidation rather than conservative alias preservation inside the hash table:

- `invalidate_reg`
  Removes or ages out register-derived facts by quantity change and `reg_tick` increment. Hard registers get overlap-aware cleanup across all covered hard-reg numbers.

- `invalidate`
  Handles registers, subregs, memory, `PARALLEL`, and disjoint return structures. Memory invalidation uses canonicalized addresses plus `check_dependence` and `canon_anti_dependence` to remove overlapping memory expressions.

- `invalidate_memory`
  Flushes all expressions involving mutable memory.

- `remove_invalid_refs` / `remove_invalid_subreg_refs`
  Sweep stale expressions that still mention a register after its tick changed.

Matching depends on:

- `hash_rtx` / `canon_hash` / `safe_hash`
  Produce mode-sensitive hashes that treat equivalent registers by quantity rather than raw regno.

- `exp_equiv_p`
  Structural equivalence checker aware of commutativity, register quantities, alias-space restrictions on MEMs, and special handling for `ASM_OPERANDS`.

- `canon_reg`
  Rewrites pseudos to the "oldest" equivalent register in the quantity chain, using validation when operating directly on an insn.

### Late dead-code cleanup

The same file also defines `delete_trivially_dead_insns`. It is not just a generic helper; `cse2` and `cse_local` depend on it to capitalize on values made redundant by CSE. The function:

- counts pseudo uses and stores,
- handles debug-insn liveness separately when needed,
- walks backward deleting dead setters and no-op copies,
- optionally materializes `DEBUG_EXPR`s so debug locations survive pseudo deletion,
- updates DF and CFG bookkeeping as it deletes insns.

### Fixed condition-code cleanup

`cse_condition_code_reg` and `cse_cc_succs` implement a specialized post-loop optimization for targets with fixed CC registers. The code looks for successor blocks that redundantly recompute the same CC-setting expression and deletes those duplicate sets, sometimes after changing the CC mode to a backend-declared compatible mode.

## Dependencies

`cse.cc` is deeply embedded in GCC RTL infrastructure. Key dependency categories are:

- RTL core and manipulation:
  `rtl.h`, `emit-rtl.h`, `rtl-iter.h`, `rtlanal.h`, `expr.h`, `recog.h`

- CFG and basic-block traversal:
  `cfghooks.h`, `cfgrtl.h`, `cfganal.h`, `cfgcleanup.h`

- Dataflow and liveness:
  `df.h`

- Alias and memory dependence reasoning:
  `alias.h`, `rtlhooks-def.h`

- Target/backend hooks:
  `target.h`, `backend.h`, `function-abi.h`, `tm_p.h`, `insn-config.h`

- Pass infrastructure:
  `tree-pass.h`, `toplev.h`, `dbgcnt.h`

Specific external services used heavily include:

- `df_analyze`, `df_get_live_in`, `df_get_live_out`, `df_insn_rescan`, `df_notes_rescan`
- `init_alias_analysis`, `end_alias_analysis`, `canon_anti_dependence`
- `pre_and_rev_post_order_compute`, `cleanup_cfg`, `purge_dead_edges`, `purge_all_dead_edges`
- `targetm.gen_jump`, `targetm.const_anchor`, `targetm.fixed_condition_code_regs`, `targetm.cc_modes_compatible`
- `rtx_cost`, `simplify_gen_subreg`, `validate_change`, `apply_change_group`

## Integration Points

This file integrates with GCC's pass pipeline and later RTL cleanup in several ways:

- It exports constructors for three passes:
  - `make_pass_cse`
  - `make_pass_cse2`
  - `make_pass_cse_after_global_opts`

- It communicates pass effects through:
  - `cse_cfg_altered`
  - `cse_jumps_altered`
  - `recorded_label_ref`
  - `cse_not_expected`

- It relies on later jump/CFG cleanup rather than fully normalizing everything itself. When jumps are simplified to direct labels or no-ops, later `rebuild_jump_labels` and `cleanup_cfg` are expected to restore global consistency.

- It updates dataflow note state when changing or synthesizing `REG_EQUAL` notes, so later passes can trust the note graph.

- Its quantity-based equivalence model is local to each processed path; it does not persist knowledge across merge points, which means it composes safely with global optimizers like GCSE rather than duplicating their scope.

- The fixed-CC cleanup is intentionally deferred to `cse2`, after jump bypassing, because the file comment notes that earlier execution would interfere with bypass-jump reasoning.

## Risks

### Correctness sensitivity around invalidation

The pass is only as correct as its invalidation discipline. Stale table entries can miscompile code by reusing an expression after a hidden register or memory change. The implementation contains several defensive mechanisms for this:

- `reg_tick` / `reg_in_table` epochs
- explicit sweeps like `remove_invalid_refs`
- conservative `invalidate_memory` on uncertain stores and non-const/non-pure calls
- `flush_hash_table` after too many insns to cap pathological state growth

Even so, this is a fragile area because many transformations are profitable only if alias and register-overlap assumptions are exact.

### Mode and subreg hazards

The file has repeated special cases for `SUBREG`, `STRICT_LOW_PART`, `ZERO_EXTRACT`, paradoxical subregs, and fixed CC modes. That is a signal that mode mismatches are a major source of latent bugs. Mis-handling one of these forms can produce invalid RTL or silently change semantics by widening, truncating, or reinterpreting a value incorrectly.

### Hard-register legality

CSE tries hard not to extend the live range of hard registers when that could hurt reload or violate target constraints. `hash_rtx` can refuse to record some hard-register expressions at all, and `canon_reg` refuses to replace hard-register occurrences in many cases. Backend-specific register classes and spill behavior therefore materially affect both correctness and optimization quality.

### CFG mutation during local scanning

`cse_insn` can delete insns, rewrite jumps, and change the path structure while the enclosing EBB scan is still in progress. `cse_find_path` and `cse_extended_basic_block` contain explicit repair logic for this, which suggests that path invalidation after CFG edits is a known complexity. Regressions here may show up as skipped blocks, double-visited blocks, or stale visited-bit state.

### Debug-info interaction

`delete_trivially_dead_insns` contains a dedicated path for preserving debug semantics with `DEBUG_EXPR`s and resetting dead debug locations. That is a signal that dead-code cleanup can otherwise damage debug fidelity even when generated code remains correct.

## Test/Build Signals

The file contains several built-in signals useful when validating changes:

- Pass names and timing buckets:
  - `cse1` under `TV_CSE`
  - `cse2` under `TV_CSE2`
  - `cse_local` under `TV_CSE`

- Dump hooks:
  - `dump_flow_info` before each main entry
  - `cse_dump_path` for followed EBB paths
  - `fprintf` in `delete_trivially_dead_insns` reporting deleted trivially dead insns

- Assertions:
  - `gcc_assert (next_qty <= max_qty)` checks quantity sizing.
  - `gcc_assert` in CC-mode rewriting verifies backend compatibility claims.
  - Additional assertions in path handling and validation guard many internal invariants.

- Dataflow rescans:
  - `df_notes_rescan` and `df_insn_rescan` are invoked after note or debug changes, so failures around stale DF state are likely to surface quickly when this code is exercised.

- Build/pipeline expectations:
  - All pass variants finish with `TODO_df_finish`, so DF consistency is part of the contract.
  - `cleanup_cfg`, `rebuild_jump_labels`, and dead-edge purging are expected follow-up steps after successful transformations.

There are no selftests in this file, and it does not define standalone unit-style checks. Validation therefore mainly comes from GCC RTL dump inspection, assertion-enabled builds, target bootstrap/regression runs, and tests that stress local value numbering, jump simplification, debug preservation, and fixed-CC backends.

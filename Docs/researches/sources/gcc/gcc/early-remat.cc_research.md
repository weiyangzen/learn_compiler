# Research: sources/gcc/gcc/early-remat.cc

## Purpose

`early-remat.cc` implements GCC's early RTL rematerialization pass, run before register allocation. Its goal is to avoid expensive spills for selected pseudo-register modes by recomputing values around calls rather than preserving them in stack slots.

The file's own overview makes the target use case clear: modes such as AArch64 SVE vectors and predicates, where spills are expensive and there may be no suitable call-preserved registers. The pass is therefore profitability-driven and target-guided rather than a general rematerialization pass for all pseudos.

## Important APIs/Data Structures

### Block state

`struct remat_block_info` stores all per-basic-block state needed across the pass:

- reaching-definition sets: `rd_in`, `rd_out`, `rd_gen`, `rd_kill`, `rd_after_call`
- availability sets: `available_in`, `available_locally`, `available_out`
- rematerialization requirements: `required_in`, `required_after_call`
- structural metadata: `last_call`, `num_candidates`, `first_candidate`
- profitability/control flags: `remat_frequency`, `abnormal_call_p`, `visited_p`, `remat_frequency_valid_p`, `local_remat_cheaper_p`

This structure is the backbone of both local and global phases.

### Candidate state

`struct remat_candidate` models one defining instruction that might be copied or converted into a constant move:

- `regno`: pseudo defined by the instruction
- `copy_regno`: temporary used when the original destination/register cannot be reused safely
- `constant_p`, `can_copy_p`, `validated_p`, `stabilized_p`, `visited_p`
- `hash` and `equiv_class` for value numbering
- `insn` and `remat_rtx` for the original instruction/pattern or constant value
- `uses`: transitive input candidate set after reaching-definition resolution
- `clobbers`: hard-register side effects of rematerializing the candidate and its dependencies

### Equivalence classes

`struct remat_equiv_class` groups candidates with the same computed value:

- `members`
- `earliest`
- `representative`

This lets the pass canonicalize multiple reaching definitions that are value-equivalent instead of syntactically unique.

### Main pass class

`class early_remat` owns the pass algorithm and state:

- selected modes in `m_selected_modes`
- candidate vector `m_candidates`
- candidate register bitmap `m_candidate_regnos`
- per-block info `m_block_info`
- per-register candidate mapping `m_regno_to_candidates`
- bitmap obstack and temporary bitmaps
- value numbering hash table `m_value_table`

The class provides helpers for candidate discovery, dataflow, validation, stabilization, profitability analysis, and final emission.

### GCC interfaces used directly

Key APIs referenced in the file include:

- DF/liveness/dataflow: `df_analyze`, `df_simple_dataflow`, `DF_LR_IN`, `DF_LR_OUT`, `DF_REG_DEF_CHAIN`, `FOR_EACH_INSN_USE`, `FOR_EACH_INSN_DEF`
- RTL inspection/mutation: `PATTERN`, `find_reg_equal_equiv_note`, `may_trap_p`, `validate_change`, `verify_changes`, `apply_change_group`, `copy_insn`
- RTL emission: `gen_move_insn`, `emit_insn_before`, `emit_insn_after`
- CFG/frequency: `FOR_EACH_BB_FN`, edge iterators, `count.to_frequency`
- target hooks: `targetm.select_early_remat_modes`, `targetm.legitimate_constant_p`, `targetm.cannot_copy_insn_p`

## Control Flow

The file contains a clear multi-phase pipeline:

1. `pass_early_remat::gate` enables the pass only when `optimize > 1` and `NUM_POLY_INT_COEFFS > 1`.
2. `execute` asks the target hook `select_early_remat_modes` which machine modes are worth rematerializing.
3. `early_remat::run` calls `df_analyze`, then performs:
   - `collect_candidates`
   - `init_block_info`
   - `sort_candidates`
   - `finalize_candidate_indices`
   - `compute_rd`
   - `decide_candidate_validity`
   - `local_phase`
   - `global_phase`

### Candidate collection

`interesting_regno_p` filters pseudos to those with selected modes, actual definitions, and no possibility of being live out of entry. `maybe_add_candidate` then screens each defining instruction:

- must be an ordinary non-control-flow instruction
- may use `REG_EQUAL`/`REG_EQUIV` to rematerialize as a direct constant move
- must not be rejected by target copy restrictions
- must not trap
- must not read mutable memory
- must not define extra pseudos
- must tolerate replacement of non-fixed hard-register uses with pseudos

If at least one definition of a pseudo is suitable, unsuitable definitions are still added as dummy candidates so reaching-definition analysis can reason about the register correctly.

### Sorting and reaching definitions

Candidates are sorted by CFG postorder and reverse LUID within a block so dependencies point from lower candidate indices to higher ones. `compute_rd` then:

- builds `rd_kill`/`rd_gen`
- initializes live-in maxima through `available_in`
- runs `df_simple_dataflow`
- scans candidates again to derive each candidate's reaching input definitions in `uses`

### Validation and value numbering

`decide_candidate_validity` walks candidates in dependency order, rejecting any that:

- depend on already-invalid candidates
- participate in dependency cycles
- observe multiple non-equivalent reaching definitions for an input register

Valid candidates then get:

- final input canonicalization through `check_candidate_uses`
- hard-register clobber summaries through `compute_clobbers`
- value-number assignment through `assign_value_number`

Equivalent values are grouped via the hash table and `record_equiv_candidates`.

### Local phase

`process_block` scans each block forward, tracks candidate requirements between calls, and opportunistically emits rematerialization after non-final calls when the need is fully local to the block. It also computes:

- `required_in`
- `required_after_call`
- `available_locally`
- `rd_after_call`
- `last_call`

### Global phase

`compute_availability` solves a forward availability problem for candidates that can be used without rematerialization. `choose_rematerialization_points` then decides whether values required at block entry should stay there or move into predecessors, based on:

- legality across edges
- abnormal-call restrictions
- ambiguous reaching definitions at block entry
- hard-register clobbers against `DF_LR_IN`
- execution-frequency comparison between local remat and predecessor remat

Finally, `emit_remat_insns_for_block` emits queued copies at block heads and after last calls.

### Emission/stabilization path

When the pass emits a copy of a candidate, it may first:

- stabilize non-candidate inputs by inserting temporary moves (`stabilize_pattern`)
- redirect the candidate destination to a fresh pseudo (`replace_dest_with_copy`)
- redirect candidate inputs to copies when the original register is unsafe or ambiguous (`stabilize_candidate_uses`)

The final copy is emitted either as a `gen_move_insn` of a constant or as a copied RTL pattern inserted with `emit_insn_after`.

## Dependencies

The file is tightly bound to GCC RTL infrastructure. It includes and uses:

- core RTL headers such as `rtl.h`, `emit-rtl.h`, `recog.h`, `rtlhash.h`, `rtl-iter.h`
- dataflow and pass machinery via `df.h` and `tree-pass.h`
- target hooks through `target.h`
- register/ABI knowledge through `regs.h` and `function-abi.h`
- hashing utilities through `inchash.h`

Despite being an RTL pass, it also includes `tree.h` and `expr.h` solely for `gen_move_insn`, which the file itself marks with a `FIXME`.

## Integration Points

- The pass is registered as `early_remat` through `make_pass_early_remat` and `pass_data_early_remat`.
- It integrates with target back ends through three hooks:
  - `select_early_remat_modes`
  - `legitimate_constant_p`
  - `cannot_copy_insn_p`
- It depends on DF liveness and reaching-definition infrastructure being correct before execution and declares `TODO_df_finish` on exit.
- It rewrites RTL in place, so downstream register allocation and later RTL passes consume the newly emitted rematerialization instructions and any fresh pseudos.
- It respects call ABI information through `insn_callee_abi(call).full_reg_clobbers()`, which is central to deciding whether a remat copy can safely be placed around calls.

## Risks

- Profitability is heuristic. The pass uses block frequency and predecessor frequency sums, which may mispredict benefit on unusual CFGs.
- Candidate legality is conservative but still subtle; the code assumes copied instructions preserve meaning if non-fixed hard registers can be replaced and non-candidate uses are stabilized.
- The pass intentionally adds dummy non-copyable candidates for reaching-definition precision. Bugs in later filtering could accidentally treat those as rematerializable.
- Ambiguous reaching definitions are handled with equivalence classes, but correctness depends on hashing and RTL equality recognizing true semantic equivalence.
- `stabilize_pattern` edits original instruction patterns and propagates them to equivalent candidates. That is efficient, but it raises the cost of incorrect assumptions about shared structure or change validity.
- Movement across CFG edges is forbidden for EH edges and abnormal-call blocks, so some profitable cases are abandoned and left to spilling.
- Hard-register clobber handling is critical. If a target understates copy/clobber behavior, the pass could insert invalid instructions.

## Test/Build Signals

- The pass contains extensive `dump_file` tracing for candidate discovery, equivalence, dataflow sets, movement decisions, and emitted instructions. That is the strongest built-in observability signal.
- There are many `gcc_checking_assert` and `gcc_assert` checks around reaching-definition uniqueness, canonicalization, and change validity, indicating the pass expects internal invariants to be exercised in checking builds.
- The pass relies on `verify_changes` and `apply_change_group` before committing pattern edits, which serves as a local correctness gate during transformation.
- Registration metadata in `pass_data_early_remat` and `make_pass_early_remat` is a build integration signal that the pass is part of GCC's RTL optimization pipeline.
- There are no explicit tests in this file, so confidence comes from pass dumps, checking builds, and backend-specific regression coverage elsewhere in the compiler pipeline.

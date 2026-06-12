# Research: sources/gcc/gcc/combine.cc

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_fcbefc79ba59_0001: lines 1-7804
- chunk_9fed8b3c1ca2_0002: lines 7805-15280

## Synthesized Findings

### chunk_fcbefc79ba59_0001 lines 1-7804

# Chunk Research: chunk_fcbefc79ba59_0001

Source path: `sources/gcc/gcc/combine.cc`  
Line range: 1-7804

## Scope

This chunk covers the front half of GCC's RTL combiner pass. It includes the file prologue, pass-local global state, LOG_LINK construction, per-register value fact collection, the main `combine_instructions` scan, the large speculative `try_combine` engine, undo handling, split-point selection, substitution and recursive RTL simplification, and the beginning of extraction construction.

The chunk ends inside `make_extraction()` at line 7804. The rest of extraction generation, field assignment reconstruction, lowpart helpers, comparison simplification, note/link distribution, value tracking callbacks, and the pass wrapper continue outside this chunk.

## APIs And Entry Points

- Main combiner entry in this chunk:
  - `combine_instructions(rtx_insn *f, unsigned int nregs)` drives the pass over all basic blocks, builds LOG_LINKS, computes initial bit/sign facts, tries two-, three-, and selected four-insn combinations, updates CFG after direct jump/trap simplifications, and releases pass-local storage.
- Candidate and safety predicates:
  - `can_combine_def_p(df_ref)`, `can_combine_use_p(df_ref)`
  - `cant_combine_insn_p(rtx_insn *)`
  - `can_combine_p(...)`
  - `combinable_i3pat(...)`
  - `contains_muldiv(rtx)`
  - `likely_spilled_retval_p(rtx_insn *)`
  - `can_change_dest_mode(rtx, bool, machine_mode)`
  - `reg_subword_p(rtx, rtx)`
  - `is_parallel_of_n_reg_sets(rtx, int)`
  - `can_split_parallel_of_n_reg_sets(rtx_insn *, int)`
  - `is_just_move(rtx_insn *)`
- LOG_LINK and use discovery:
  - `create_log_links()`
  - `insn_a_feeds_b(rtx_insn *, rtx_insn *)`
  - `find_single_use_1(rtx, rtx *)`
  - `find_single_use(rtx, rtx_insn *, rtx_insn **)`
- Speculative mutation and rollback:
  - `do_SUBST`, `do_SUBST_INT`, `subst_mode`, `do_SUBST_LINK`
  - macros `SUBST`, `SUBST_INT`, `SUBST_LINK`
  - `get_undo_marker()`, `undo_to_marker(void *)`, `undo_all()`, `undo_commit()`
- Core combining and recognition:
  - `try_combine(rtx_insn *i3, rtx_insn *i2, rtx_insn *i1, rtx_insn *i0, bool *new_direct_jump_p, rtx_insn *last_combined_insn)`
  - `combine_validate_cost(...)`
  - `combine_split_insns(...)`
  - `adjust_for_new_dest(rtx_insn *)`
- Substitution and simplification:
  - `subst(rtx, rtx, rtx, bool, bool, bool)`
  - `find_split_point(rtx *, rtx_insn *, bool)`
  - `maybe_swap_commutative_operands(rtx)`
  - `combine_simplify_rtx(rtx, machine_mode, bool, bool)`
  - `simplify_if_then_else(rtx)`
  - `simplify_set(rtx)`
  - `simplify_logical(rtx)`
  - `expand_compound_operation(rtx)`
  - `expand_field_assignment(const_rtx)`
  - beginning of `make_extraction(...)`
- Register fact setup:
  - `init_reg_last()`
  - `setup_incoming_promotions(rtx_insn *)`
  - `sign_extend_short_imm(rtx, machine_mode, unsigned int)`
  - `update_rsp_from_reg_equal(reg_stat_type *, rtx_insn *, const_rtx, rtx)`
  - `set_nonzero_bits_and_sign_copies(rtx, const_rtx, void *)`
- Pass hooks installed here:
  - `combine_rtl_hooks` overrides lowpart generation and value-query hooks with combine-specific helpers declared in this chunk and implemented later.

## Major Data Structures And State

`reg_stat_type` is the central per-register state record. Fields in this chunk track:

- last death and last set insns;
- last known set value and the label/table ticks that determine whether that value can be reused;
- known zero bits, sign-bit copies, and mode of the last set;
- whether a register is invalid inside another recorded expression;
- whole-function facts about `nonzero_bits`, `sign_bit_copies`, and recent truncation.

Important pass globals:

- Counters: `combine_attempts`, `combine_merges`, `combine_extras`, `combine_successes`.
- REG_EQUAL substitution workaround: `i2mod`, `i2mod_old_rhs`, `i2mod_new_rhs`.
- Register facts: `reg_stat`, `reg_n_sets_max`, `nonzero_bits_mode`, `nonzero_sign_valid`.
- Memory/call barriers: `mem_last_set`, `last_call_luid`.
- Current substitution context: `subst_insn`, `subst_low_luid`, `newpat_used_regs`.
- Rescan hints: `added_links_insn`, `added_notes_insn`.
- Current block policy: `this_basic_block`, `optimize_this_for_speed_p`.
- Instruction-indexed state: `max_uid_known`, `uid_insn_cost`, `uid_log_links`.
- EBB validity ticks: `label_tick`, `label_tick_ebb_start`.
- Speculative edit state: `undobuf`, with undo records for RTL pointer replacement, integer replacement, register mode replacement, and LOG_LINK pointer replacement.

`insn_link` represents a LOG_LINK entry: producer insn, fed register number, an insn-count field used by later distribution code, and a next pointer. Links are allocated from `insn_link_obstack` and accessed through `LOG_LINKS(insn)`.

## Control Flow

### Initialization And LOG_LINK Construction

`combine_instructions()` first locates the first real insn, resets counters, installs combine-specific RTL hooks, grows `reg_stat`, initializes volatile-recognition state, allocates per-UID cost/link arrays, and initializes LOG_LINK storage.

The pass then performs a first full block scan with `nonzero_sign_valid == 0`. During this scan it:

- records incoming argument promotions via `setup_incoming_promotions()`;
- constructs LOG_LINKS with `create_log_links()`;
- increments `label_tick` per block and resets `label_tick_ebb_start` at EBB boundaries;
- uses `note_stores()` plus `set_nonzero_bits_and_sign_copies()` to collect whole-function facts;
- records deaths/sets;
- accounts for `REG_INC` notes under `AUTO_INC_DEC`;
- records initial `insn_cost()` values in `uid_insn_cost`.

After this fact-collection scan, `nonzero_sign_valid` becomes true, `init_reg_last()` clears the volatile last-value portion of `reg_stat`, incoming promotions are installed again, and the pass scans forward trying actual combinations.

`create_log_links()` walks each basic block backwards using DF refs. For each def, it links to the next use in the same block unless the def/use is filtered out, the hard register use is inside asm, or a duplicate link already exists. It intentionally does not cross basic blocks.

### Main Combination Loop

For each nondebug insn in a reachable basic block, `combine_instructions()`:

- checks promoted subregs before the insn;
- records truncated-value observations from uses;
- tries each direct LOG_LINK as a two-insn combine;
- tries linked chains and two-feeder patterns as three-insn combines when `param_max_combine_insns >= 3`;
- tries selected four-insn shapes when `param_max_combine_insns >= 4`;
- tries a special REG_EQUAL/REG_EQUIV-note substitution path by temporarily replacing `i2`'s source and tracking the old/new RHS through `i2mod*`;
- records dead/set regs if the insn survived.

Successful combinations return a rescan point. The pass may restart earlier than the current insn if note/link distribution created earlier dependencies.

At the end, the pass restores profiling hooks, purges dead edges, deletes noop moves, frees link/cost/register state, emits statistics counters, disables combine value hooks, and reinitializes normal volatile recognition.

### `try_combine()` Candidate Pipeline

`try_combine()` is the core speculative engine. It accepts up to four earlier insns `i0`, `i1`, `i2` feeding a later `i3`.

Early rejection covers:

- duplicate earlier insn arguments;
- unlikely four-insn combinations unless expensive optimizations are enabled and sources look promising;
- calls in earlier insns;
- non-combinable hard-register moves;
- likely-spilled multi-register return values;
- failing `can_combine_p()` for any earlier insn;
- multiple non-call EH side-effecting insns when non-call exceptions are enabled.

Special rewrites handled before general substitution include:

- replacing one output of a parallel `i2` with `i3`'s destination for quotient/remainder-style parallel results;
- merging a constant full-register set and a constant subword set into a single constant;
- faking an `i1` from a CC-producing parallel so branch-and-decrement patterns can be rediscovered;
- splitting a parallel of two register SETs into fake `i1`/`i2` inputs.

The general path records feed relationships and liveness facts, checks that `i3`'s pattern can accept substitution, tracks whether multiplication already exists, verifies auto-increment safety, decides whether old SETs must be preserved as extra parallel SETs, and then substitutes sources into `i3` in newest-to-oldest order.

Substitution results are rejected if:

- auto-inc side effects are duplicated or disappear;
- new pseudos are created unexpectedly;
- the new pattern becomes the sentinel clobber;
- a top-level multiply is introduced when no source had one;
- recognition fails and no legal split/rewrite can rescue it;
- a modified `other_insn` cannot be recognized;
- replacement cost exceeds original estimated cost.

If accepted, the function commits by:

- installing recognized patterns and insn codes;
- optionally updating another condition-code user insn;
- copying shared RTL where necessary;
- deleting or rewriting old insns;
- propagating debug values;
- moving and distributing death/unused/equal notes;
- redistributing LOG_LINKS;
- updating `reg_stat` and `REG_N_SETS`;
- rescanning affected DF insns;
- updating CFG for newly direct jumps, returns, traps, and noop jumps;
- committing the undo log.

### Recognition, Costing, And Splitting

`combine_validate_cost()` temporarily installs proposed patterns into `i3`, `i2`, and possibly `undobuf.other_insn`, calls `insn_cost()`, and rejects only when both old and new costs are known and the replacement is more expensive. On success it updates `uid_insn_cost`; deleted earlier insns receive zero cost.

When a combined pattern is not directly recognized, `try_combine()` can:

- ask target splitters through `combine_split_insns()`;
- try a scratch clobber based on `i2dest` and, if legal, a changed destination mode;
- preserve clobbers stripped by `recog_for_combine()`;
- split into one or two recognized insns;
- use `find_split_point()` to choose a subexpression to compute in `i2`;
- split sign-extended memory loads followed by copies;
- split independent two-SET parallels, including noop cases.

`combine_split_insns()` records max register count before and after target splitting and grows `reg_stat` if splitters create pseudos. Newly created pseudos above `reg_n_sets_max` are conservatively treated as set multiple times.

### Undo Model

All speculative in-place mutations go through `SUBST`, `SUBST_INT`, `subst_mode`, or `SUBST_LINK`. Undo records store the affected location and old contents. `undo_all()` restores all speculative changes on failure, while `undo_commit()` moves records to a free list after success. The marker APIs allow inner transformations to roll back only part of a speculation.

This design is central to the chunk: `try_combine()`, `find_split_point()`, `subst()`, and simplifiers mutate existing RTL trees while exploring alternatives.

### Substitution And Recursive Simplification

`subst()` walks RTL recursively, replacing `from` with `to` outside destinations. It treats same-register/same-mode equality specially, rejects overlapping different-mode register substitutions by returning a sentinel `CLOBBER`, avoids substituting into clobbered regs, avoids circular RTL when `x == to`, and has special handling for parallel asm operands whose inputs are shared.

After recursive substitution, it runs up to four outer-level simplification iterations through `combine_simplify_rtx()`. Constant substitutions into `SUBREG`, `ZERO_EXTEND`, `SIGN_EXTEND`, `FLOAT`, and `UNSIGNED_FLOAT` are folded immediately where possible. CONST_INT substitution into autoincrement operands is rejected to avoid invalid RTL before recognition.

`combine_simplify_rtx()` performs local algebraic and target-aware rewrites:

- canonicalizes commutative operands and some vector merge/FMA cases;
- invokes generic unary/binary/ternary/relational simplifiers;
- distributes simple operations into `IF_THEN_ELSE` arms when profitable;
- applies inverse distributive-law and associative simplifications;
- simplifies `MEM` addresses, `SUBREG`s, `NEG`, `TRUNCATE`, `CONST`, `LO_SUM`, `PLUS`, `MINUS`, `MULT`, `UDIV`, comparisons, extracts/extensions, logical ops, shifts, and low-part vector selects;
- delegates larger categories to `simplify_if_then_else()`, `simplify_set()`, `simplify_logical()`, and `expand_compound_operation()`.

### Conditional, Set, Logical, And Compound Simplification

`simplify_if_then_else()` recognizes truth-value stores, reversed truth values, arm simplifications under known branch conditions, conditional reversal, identical arms, `a == b ? b : a`, integer ABS/NEG ABS, min/max, and several store-flag-driven conversions from conditional selects to logical/arithmetic expressions.

`simplify_set()` normalizes `(set (pc) (return))`, forces integer sources to the used mode, simplifies condition-code producers together with a single condition-code user, can change CC register modes when safe, converts lowpart subreg destinations to wider operations where legal, rewrites paradoxical subreg memory loads into explicit load extensions, and rewrites some no-conditional-move `IF_THEN_ELSE` forms into logical operations. It delegates final field-assignment recognition to `make_field_assignment()`, which is only declared in this chunk.

`simplify_logical()` handles `AND` with constants through `simplify_and_const_int()` and tries distributive rewrites around `AND`/`IOR`.

`expand_compound_operation()` expands `ZERO_EXTEND`, `SIGN_EXTEND`, `ZERO_EXTRACT`, and `SIGN_EXTRACT` into shifts and masks, with special cases for provably zero high bits, zero-extension of truncates/subregs, comparison store values, endian bit positions, and scalar-integer-only safety.

`expand_field_assignment()` converts strict-low-part, zero-extract, and whole-register subreg assignments into equivalent read-modify-write bitwise expressions when scalar integer or suitable floating punning modes allow it.

### Beginning Of `make_extraction()`

The visible part of `make_extraction()` handles extraction requests over registers, memories, subregs, shifts, multiplies by powers of two, and truncates. It first tries to avoid explicit extract RTL when a field maps to a natural integer mode:

- memory fields can become adjusted-memory references when alignment, volatility, address dependence, and width checks pass;
- register fields can become lowpart or explicit `SUBREG`s if offsets validate;
- non-object fields can be forced to mode and masked;
- destination extractions return a memory or `STRICT_LOW_PART`;
- source extractions may return the field directly, a constant fold, or a chosen zero/sign extension.

The function continues after this chunk, so target-specific extraction forms and fallback generation are unresolved here.

## Dependencies

This chunk depends heavily on GCC RTL and backend infrastructure:

- RTL core and constructors: `rtx`, `rtx_insn`, `PATTERN`, `SET_SRC`, `SET_DEST`, `GET_CODE`, `XEXP`, `XVECEXP`, `gen_rtx_*`, `copy_rtx`, `copy_rtx_if_shared`.
- DF and CFG: `df_ref`, `FOR_EACH_INSN_DEF/USE`, `DF_INSN_LUID`, `df_insn_rescan`, `BLOCK_FOR_INSN`, `FOR_EACH_BB_FN`, `split_block`, `remove_edge`, `purge_all_dead_edges`, `update_cfg_for_uncondjump`.
- Recognition and target hooks: `recog_for_combine()` later in file, `insn_cost`, `split_insns`, `targetm.*`, `SELECT_CC_MODE`, `have_insn_for`, `can_conditionally_move_p`.
- RTL analysis/simplification: `single_set`, `dead_or_set_p`, `reg_used_between_p`, `modified_between_p`, `reg_overlap_mentioned_p`, `nonzero_bits`, `num_sign_bit_copies`, `simplify_*`, `make_compound_operation`, `gen_lowpart`, `lowpart_subreg`.
- Notes and debug: `REG_NOTES`, `REG_DEAD`, `REG_UNUSED`, `REG_EQUAL`, `REG_EQUIV`, `REG_INC`, `propagate_for_debug`, `MAY_HAVE_DEBUG_BIND_INSNS`.
- Register metadata: `REG_N_SETS`, `INC_REG_N_SETS`, `regno_reg_rtx`, hard register sets, fixed/global regs, frame/arg/stack pointer constants.
- Frontend/function metadata for argument promotions: `DECL_ARGUMENTS`, `DECL_INCOMING_RTL`, `DECL_ARG_TYPE`, `current_function_decl`, `cgraph_node::local_info_node`.

The chunk also declares many helpers implemented later in `combine.cc`, including combine-specific lowpart/value hooks, comparison simplification, field assignment reconstruction, note/link distribution, last-value tracking, death movement, and truncated-value recording.

## Risks And Invariants

- Speculative mutation is pervasive. Any direct RTL mutation that bypasses `SUBST` or related undo helpers can leave failed combinations partially applied.
- LOG_LINKS are local to basic blocks and are rebuilt/redistributed manually. Incorrect distribution can lead to missed combinations or invalid substitutions into values that no longer dominate a use.
- `subst_low_luid`, `label_tick`, and `last_set_*` fields are subtle correctness guards for last-value reuse. Mismanaging them can use a newly set value when the old value was required.
- The pass deliberately avoids combining across calls except for constants, volatile references except under strict checks, non-local gotos, stack/frame pointer updates, hard registers with invalid modes, likely-spilled registers, and many auto-inc cases. These restrictions protect reload/LRA, CFG, and ABI assumptions.
- `try_combine()` may alter an `other_insn` that uses condition codes. Validating and rescanning that second insn is mandatory, and REG_EQUAL/REG_EQUIV notes are conservatively discarded there.
- Changing a destination mode through `subst_mode()` mutates shared `regno_reg_rtx` state. Debug propagation temporarily restores modes to preserve debug semantics.
- Added SETs preserve live results but can duplicate volatile references or target-uncopyable insns; the code rejects those cases.
- Auto-inc counts before and after combining must match exactly, and sources with auto-inc notes must not be used more than once.
- `recog_for_combine()` may add clobbers; this chunk repeatedly checks that new clobbers do not overlap live inputs or destinations.
- Cost rejection only happens when both old and new costs are positive/known. Unknown costs allow combinations through.
- `expand_field_assignment()` and extraction simplification avoid vector/complex and too-wide host-mask cases; weakening those checks risks invalid bit arithmetic.
- The chunk uses several target macros and hooks whose behavior varies by backend, so legality is often deferred to recognition and target predicates.

## Unresolved Cross-Chunk References

The following declared or referenced behavior is not fully visible in this chunk:

- `make_extraction()` continues after line 7804, including explicit extract construction and fallback behavior.
- `get_pos_from_mask()`, `canon_reg_for_combine()`, `force_int_to_mode()`, `force_to_mode()`, `if_then_else_cond()`, `known_cond()`, `make_field_assignment()`, `apply_distributive_law()`, `distribute_and_simplify_rtx()`, `simplify_and_const_int*()`, `merge_outer_ops()`, `simplify_shift_const*()`, `recog_for_combine()`, and `gen_lowpart_for_combine*()` are declared here but implemented later.
- `simplify_compare_const()` and `simplify_comparison()` are central to comparison folding but are implemented later.
- Register value/death/note/link machinery used by `try_combine()` is implemented later: `update_table_tick()`, `record_value_for_reg()`, `check_promoted_subreg()`, `record_dead_and_set_regs*()`, `get_last_value*()`, `reg_dead_at_p*()`, `move_deaths()`, `reg_bitfield_target_p()`, `distribute_notes()`, `distribute_links()`, `mark_used_regs_combine()`, `record_promoted_value()`, `unmentioned_reg_p()`, `record_truncated_values()`, `reg_truncated_to_mode()`, and `gen_lowpart_or_truncate()`.
- The actual GCC pass object, gate/execute methods, and any final pass registration are outside this chunk.
- Comments in the prologue mention imperfect updates to `reg_live_length`, `reg_n_refs`, rare lost `REG_DEAD` notes, and LOG_LINK removal for multi-SET insns; the concrete note/link distribution code that realizes those caveats is later.


### chunk_9fed8b3c1ca2_0002 lines 7805-15280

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


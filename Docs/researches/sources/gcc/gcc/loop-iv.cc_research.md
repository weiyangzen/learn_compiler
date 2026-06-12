# Research: sources/gcc/gcc/loop-iv.cc

## Purpose
This file implements RTL-level induction-variable analysis for one loop at a time. Its main job is to infer simple induction-variable forms and loop trip counts so later RTL passes can make decisions about loop unrolling, doloop formation, branch prediction, and related loop transforms.

## Important APIs/Data Structures
- `enum iv_grd_result`: classifies whether a use has no loop-local reaching def, a single dominating def, a possible basic induction variable backedge def, or an invalid multi-def/non-dominating situation.
- `class biv_entry` plus `hash_table<biv_entry_hasher> *bivs`: caches basic induction variables for the current loop by pseudo-register number.
- `iv_ref_table` indexed by `DF_REF_ID`: memoizes `rtx_iv` results per DF definition reference via `DF_REF_IV`.
- Loop-scoped state:
  - `current_loop`
  - `clean_slate`
  - `iv_ref_table_size`
- Core public analysis/lifecycle APIs:
  - `iv_analysis_loop_init`
  - `iv_analysis_done`
  - `iv_analyze`
  - `iv_analyze_result`
  - `iv_analyze_expr`
  - `biv_p`
  - `get_iv_value`
  - `get_simple_loop_desc`
  - `free_simple_loop_desc`
  - `dump_iv_info`
- Key trip-count machinery:
  - `iv_get_reaching_def`
  - `iv_analyze_biv`
  - `iv_number_of_iterations`
  - `determine_max_iter`
  - `check_simple_exit`
  - `find_simple_exit`
- Important GCC data structures used here:
  - `rtx_iv`
  - `niter_desc`
  - `df_ref`
  - `loop`
  - RTL expressions such as `rtx`, `rtx_insn`, `edge`, `basic_block`

## Control Flow
1. `iv_analysis_loop_init(loop)` establishes the current loop, configures DF note and UD-chain problems, processes deferred rescans, runs `df_analyze_loop`, and prepares per-def memo tables.
2. Clients ask for IV information through `iv_analyze`, `iv_analyze_result`, or `iv_analyze_expr`.
3. `iv_analyze` finds the concrete use site for a register-like operand, then delegates to `iv_analyze_op`.
4. `iv_analyze_op` classifies the operand as invariant, `SUBREG`-based, maybe-BIV, or def-based:
   - invariants are encoded through `iv_constant`
   - `SUBREG` users recurse and are normalized through `iv_subreg`
   - maybe-BIV paths use `iv_analyze_biv`
   - ordinary defs are routed through `iv_analyze_def`
5. `iv_analyze_def` memoizes the result in `iv_ref_table`, preferentially uses `REG_EQUAL/REG_EQUIV` notes, then recursively decomposes arithmetic forms in `iv_analyze_expr`.
6. `iv_analyze_expr` only accepts a constrained expression family: constants, regs, lowpart `SUBREG`, sign/zero extend, `NEG`, `PLUS`, `MINUS`, constant `MULT`, and constant `ASHIFT`. It combines operand IVs via helpers like `iv_add`, `iv_mult`, `iv_shift`, and `iv_extend`.
7. `biv_p` confirms that a definition is the latch-dominating def for the register and that its inferred step is nonzero.
8. Loop exit analysis starts in `get_simple_loop_desc`, which initializes IV analysis for the loop and calls `find_simple_exit`.
9. `find_simple_exit` scans loop exits, calls `check_simple_exit`, and prefers exits with constant iteration counts when several simple exits are available.
10. `check_simple_exit` verifies dominance and control-flow shape, extracts the branch condition, and calls `iv_number_of_iterations`.
11. `iv_number_of_iterations` canonicalizes the compared IVs, accumulates required assumptions and infinite-loop conditions, derives `desc->niter_expr`, simplifies it against initial values, and either records a constant count or computes a safe upper bound through `determine_max_iter`.
12. `iv_analysis_done` tears down DF pass state, frees cached IVs, destroys the BIV table, and clears the global loop-local analysis context.

## Dependencies
- DF / dataflow infrastructure:
  - `df_set_flags`
  - `df_remove_problem`
  - `df_process_deferred_rescans`
  - `df_chain_add_problem`
  - `df_note_add_problem`
  - `df_analyze_loop`
  - `df_find_use`
  - `df_find_def`
  - `DF_*` accessors and tables
- Loop/CFG analysis:
  - `cfgloop.h`
  - dominance queries such as `dominated_by_p`
  - loop predicates like `just_once_each_iteration_p`, `finite_loop_p`, `single_exit`
- RTL builders/simplifiers:
  - `simplify_gen_binary`
  - `simplify_gen_unary`
  - `simplify_gen_relational`
  - `lowpart_subreg`
  - `gen_int_mode`
- Trip-count and loop-bound helpers from `tree-ssa-loop-niter.h`, including `record_niter_bound`.
- Diagnostics/dumping through `dump_file`, `print_rtl`, and `df_dump_region`.

## Integration Points
- `loop-unroll.cc` consumes `get_simple_loop_desc`, `biv_p`, `iv_analyze_result`, and the general trip-count logic to decide whether and how loops can be unrolled.
- Any RTL pass that needs simple IV structure or exact/upper-bound iteration counts can query this file through the exported analysis APIs.
- The implementation depends on DF state being current for the active function and loop; callers that mutate RTL significantly must respect the lifecycle and rerun or discard cached descriptions.
- `loop->simple_loop_desc` is populated here and becomes shared loop metadata for subsequent passes.

## Risks
- The implementation is intentionally narrow: only simple integer/pointer IV shapes and a small arithmetic vocabulary are accepted. More complex expressions degrade to “not simple,” which can silently disable downstream optimizations.
- Analysis state is globally scoped to `current_loop`, `bivs`, and `iv_ref_table`, so misuse across loops or stale DF state can produce incorrect reuse.
- Subreg and extend canonicalization is subtle. The comments around canonicalization, overflow assumptions, and `first_special` indicate correctness depends on carefully maintained arithmetic invariants.
- The trip-count solver records assumptions, “noloop” predicates, and “infinite” predicates separately. A bug in simplification or predicate interpretation would affect both optimization profitability and correctness.
- `REG_EQUAL` note usage in `iv_analyze_def` is profitable but risky if notes become stale after RTL rewriting.

## Test/Build Signals
- This file emits detailed dump output for IV forms, simple-loop descriptions, assumptions, finiteness, and iteration expressions, which is a strong sign it is intended to be debugged through RTL dump comparisons.
- It integrates directly with DF setup/teardown and loop-bound recording, so compile-time verification failures are likely to surface if its invariants break.
- Because `loop-unroll.cc` calls into this file on hot decision paths, RTL loop-optimization regressions and loop-trip-count tests are the clearest indirect signal for correctness.

# Research: sources/gcc/gcc/gcse.cc

## Purpose

`gcse.cc` implements GCC's RTL-level global common subexpression elimination family: partial redundancy elimination (PRE), hard-register PRE, code hoisting, and supporting load/store motion. It builds expression tables over RTL `set` patterns, runs dataflow to identify redundancies or hoistable computations, rewrites instructions, and exposes the pass objects that plug into GCC's RTL pass pipeline.

## Important APIs/data structures

- `struct gcse_expr`: canonical entry for an optimizable RTL expression, carrying the `rtx` expression, bitmap index, anticipatable/available occurrence lists, the synthesized reaching register, and a hoist-distance budget.
- `struct gcse_occr`: per-basic-block occurrence record for a `gcse_expr`, including the producing instruction and bookkeeping flags (`deleted_p`, `copied_p`).
- `struct gcse_hash_table_d expr_hash_table`: bucketed hash table used to canonicalize expressions and assign bitmap indices for PRE/hoisting dataflow.
- `struct ls_expr`: specialized record for load/store motion, tracking MEM patterns, related stores, hash identity, and the reaching register used when rewriting memory traffic.
- `struct bb_data`: per-basic-block auxiliary state used by hoisting, especially register-pressure and liveness snapshots when `-fira-hoist-pressure` is active.
- `bool can_assign_to_reg_without_clobbers_p(rtx, machine_mode)`: validates whether an expression can safely be materialized into a register without unwanted hard-register clobbers.
- `rtx_insn *prepare_copy_insn(rtx reg, rtx exp)`: synthesizes instruction sequences that compute an expression into a destination register.
- `rtx_insn *insert_insn_end_basic_block(rtx_insn *pat, basic_block bb)` and `insert_insn_start_basic_block(...)`: placement helpers that insert synthesized instruction sequences while respecting jumps, EH edges, calls, labels, and block notes.
- Pass entry points:
  - `execute_rtl_pre()`
  - `execute_hardreg_pre()`
  - `execute_rtl_hoist()`
  - pass factories `make_pass_rtl_pre`, `make_pass_hardreg_pre`, `make_pass_rtl_hoist`
- Exported cross-file hooks declared in `gcse.h`:
  - `gcse_or_cprop_is_too_expensive`
  - `insert_insn_end_basic_block`
  - `gcse_cc_finalize`

## Control flow

- Initialization for PRE/hoisting starts in `execute_rtl_pre`, `execute_hardreg_pre`, or `execute_rtl_hoist`. Each removes unreachable blocks, recomputes DF data, runs one optimization pass, and cleans up CFG if changes were made.
- `one_pre_gcse_pass()` is the main PRE driver:
  - rejects tiny or overly expensive CFGs via `gcse_or_cprop_is_too_expensive`
  - initializes alias analysis, obstacks, bitmap/memory tables, fake exit edges, and optional load-motion state
  - hashes eligible expressions with `compute_hash_table`
  - allocates PRE bitmaps, computes local properties and LCM-based insertion/deletion maps via `compute_pre_data`
  - performs transformations in `pre_gcse`
  - frees load-motion, edge, hash, alias, and obstack state
- `pre_gcse(edge_list *)` performs the rewrite phase:
  - `pre_delete()` removes fully redundant occurrences
  - `pre_edge_insert()` schedules edge insertions to make partial redundancies fully redundant
  - `pre_insert_copies()` backfills reaching-register copies for non-hardreg PRE
  - `commit_edge_insertions()` materializes pending insertions
- `compute_pre_data()` computes local transparency/availability/anticipatability, derives kill sets, optionally prunes hard-register uses, runs `pre_edge_lcm`, then prunes cases where insertions are too expensive relative to deletions.
- `one_code_hoisting_pass()` mirrors the PRE structure but uses `compute_code_hoist_data()` plus `hoist_code()` instead of LCM insertion/deletion.
- `hoist_code()` walks the dominator tree, finds expressions busy at a block exit, checks whether occurrences in dominated blocks can be hoisted to the dominator, optionally accounts for IRA register-pressure effects, inserts one synthesized computation in the dominator, and rewrites/deletes dominated occurrences.
- Load/store motion augments PRE by identifying MEM expressions that are only self-killed, allowing loads to move and stores to be pushed later when safe.
- `gcse_cc_finalize()` clears file-static state (`test_insn`) so the compiler can be rerun in-process.

## Dependencies

- Core GCC RTL and CFG infrastructure: `rtl.h`, `cfgrtl.h`, `cfganal.h`, `lcm.h`, `cfgcleanup.h`, `recog.h`, `regs.h`, `df.h`.
- Alias and memory analysis: `expr.h`, `memmodel.h`, `init_alias_analysis` / `end_alias_analysis`.
- Target/backend hooks: `backend.h`, `target.h`, `tm_p.h`, `insn-config.h`, `function-abi.h`.
- Register allocation and pressure modeling: `ira.h`, `regstat_*`, `ira_set_pseudo_classes`, pressure-class tables.
- Pass framework and diagnostics: `tree-pass.h`, `dbgcnt.h`, `diagnostic-core.h`, `intl.h`.
- Local headers: `gcse.h`, `gcse-common.h`, generated GC metadata `gt-gcse.h`.

## Integration points

- The pass classes register this file's logic into GCC's RTL pipeline under pass names `"rtl pre"`, `"hardreg_pre"`, and `"hoist"`.
- `flag_rerun_cse_after_global_opts` communicates to later optimization scheduling that a CSE rerun is worthwhile after PRE/hoisting changed the RTL.
- Load/store motion depends on surrounding CFG and alias machinery, and its inserted instructions are committed through GCC's generic edge-insertion infrastructure.
- `insert_insn_end_basic_block` is exported for reuse outside this file, so other code can leverage the same placement logic.
- `gcse_cc_finalize` is invoked from `toplev::finalize` to reset persistent state across same-process compiler invocations.

## Risks

- PRE and hoisting deliberately create new pseudos and extend live ranges; if follow-up copy propagation or register allocation does not recover well, code size or spill pressure can regress.
- `gcse_or_cprop_is_too_expensive` disables the optimization on dense CFGs or large bitmap requirements; behavior depends on graph shape and tuning parameters, so performance/debugging can vary sharply by function.
- The file explicitly notes incomplete handling for some `PARALLEL` single-set cases, meaning redundancy opportunities may be skipped to avoid unsafe insertions.
- Load/store motion is alias-sensitive; mistakes in kill/conflict reasoning would produce invalid memory motion.
- Hard-register PRE is target-configured via `HARDREG_PRE_REGNOS`; target definitions that expose registers with unusual semantics could make profitability or safety fragile.
- Insertion helpers must thread around jumps, abnormal edges, EH-sensitive calls, parameter setup, labels, and notes; placement bugs here would corrupt CFG/block ownership or operand notes.

## Test/build signals

- This file is compiled into GCC proper and depends on the normal backend build for validation; any signature drift against RTL/DF/IRA APIs will fail the compiler build.
- Pass dumping support is extensive: `dump_hash_table`, substitution/create counters, register-pressure dumping, and per-pass summaries provide runtime signals during `-fdump-rtl-*` style debugging.
- Correctness signals include successful `df_analyze`, CFG cleanup after transformations, and absence of disabled-optimization warnings from `gcse_or_cprop_is_too_expensive`.
- Regression coverage is likely indirect through GCC optimization tests that exercise PRE, hoisting, load/store motion, and target-specific hard-register behavior rather than through file-local unit tests.

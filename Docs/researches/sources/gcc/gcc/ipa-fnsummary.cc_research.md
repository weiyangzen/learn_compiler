# Research: sources/gcc/gcc/ipa-fnsummary.cc

## Purpose

`ipa-fnsummary.cc` implements GCC's interprocedural function-summary analysis used primarily by inlining and related IPA heuristics. It computes per-function and per-call summaries for estimated size, time, stack usage, predicate-dependent simplifications, loop-related inline hints, and argument-change behavior. It also maintains those summaries across inlining, and serializes/deserializes them for LTO/WPA.

## Important APIs and Data Structures

- `ipa_fn_summaries`, `ipa_size_summaries`, `ipa_call_summaries`: global summary tables keyed by `cgraph_node` or `cgraph_edge`.
- `ipa_fn_summary::account_size_time(...)`: central accumulator for predicate-guarded size/time entries.
- `evaluate_properties_for_edge(...)`: derives known constants, value ranges, aggregate values, and polymorphic contexts for a call edge.
- `compute_fn_summary(...)` and `analyze_function_body(...)`: main summary builders for one function.
- `estimate_edge_size_and_time(...)`, `estimate_calls_size_and_time(...)`, `summarize_calls_size_and_time(...)`: query/update helpers for context-sensitive estimates.
- `ipa_merge_fn_summary_after_inlining(...)`: remaps callee summary predicates and merges callee costs into the caller after an inline decision.
- `ipa_update_overall_fn_summary(...)`: recomputes aggregate size/time after incremental changes.
- LTO streaming hooks:
  - `ipa_fn_summary_generate()`
  - `ipa_fn_summary_write()`
  - `ipa_fn_summary_read()`
  - `read_ipa_call_summary()`
  - `write_ipa_call_summary()`
- Pass registrations:
  - `pass_local_fn_summary`
  - `pass_ipa_free_fn_summary`
  - `pass_ipa_fn_summary`

Key internal state includes:

- `size_time_entry`: one predicate-conditioned contribution to function size/time.
- `ipa_predicate` and `conditions`: compact representation of facts such as known constants or "not inlined".
- `inline_param_summary` on each edge: records parameter change probabilities and memory/SRA properties.
- `ipa_auto_call_arg_values`: carries known constants, ranges, aggregate contents, and polymorphic contexts into edge evaluation.
- `edge_predicate_pool`: allocator for predicates attached to edges and temporary CFG annotations.

## Control Flow

Summary generation starts in `ipa_fn_summary_generate()`, which allocates the summary tables, enables insertion hooks, registers cgraph hooks, marks functions as versionable, and analyzes each defined non-alias function that is relevant for optimization or LTO.

Per-function analysis flows through `inline_analyze_function()` into `compute_fn_summary(node, false)`. `compute_fn_summary` resets old summaries, initializes stack-size estimates, handles thunks as a special fast path, and otherwise calls `analyze_function_body(node, early)`.

`analyze_function_body` is the main scanner:

- It prepares dominance and optionally loop/IPA parameter analysis.
- It resets predicate tables and seeds unconditional and `not_inlined` baseline costs.
- It computes basic-block predicates with `compute_bb_predicates(...)`.
- It marks necessary statements, then walks basic blocks in preorder/reverse-postorder.
- For each statement, it estimates insn size/time, computes non-constant predicates, and:
  - updates `ipa_call_summary` for direct calls,
  - attaches edge predicates,
  - records per-parameter change probabilities,
  - accounts non-call costs into `size_time_table`,
  - tracks floating-point usage and target-specific summary bits.
- After statement scanning, it computes loop iteration and loop stride predicates for inline hints.
- It then tears down temporary CFG annotations and writes back final `time`, `self_size`, and stack data.

For call-context reasoning, `evaluate_properties_for_edge(...)` inspects `ipa_edge_args_sum`, `ipa_node_params_sum`, call arguments, VRP/FRE availability, and polymorphic-call uses to populate clauses and known-value structures. Those facts later drive `ipa_call_context::estimate_size_and_time(...)`.

After inlining, `ipa_merge_fn_summary_after_inlining(...)`:

- fetches callee and caller summaries,
- computes the inlining clause for the edge,
- remaps predicates through argument mappings and aggregate offsets,
- merges callee body entries into the caller,
- remaps edge summaries and loop-hint predicates,
- updates stack growth,
- removes the optimized-out call cost,
- drops obsolete callee/edge summaries.

For LTO/WPA, `ipa_fn_summary_write()` streams function summaries, conditions, size/time tables, loop predicates, builtin-constant parameter lists, and per-edge call summaries into `LTO_section_ipa_fn_summary`. `ipa_fn_summary_read()` rebuilds the same structures, reestablishes cgraph hooks, and reenables insertion hooks.

## Dependencies

The file depends heavily on GCC middle-end and IPA infrastructure:

- GIMPLE/SSA/CFG: `gimple.h`, `ssa.h`, `gimple-iterator.h`, `tree-cfg.h`, `cfganal.h`
- Callgraph and summaries: `cgraph.h`, `symbol-summary.h`, `symtab-clones.h`
- IPA constant propagation and jump functions: `ipa-cp.h`, `ipa-prop.h`
- Predicate and estimate machinery: `ipa-predicate.h`, `sreal.h`
- Loop and scalar-evolution analysis: `cfgloop.h`, `tree-ssa-loop.h`, `tree-scalar-evolution.h`
- Range reasoning: `gimple-range.h`
- LTO streaming: `tree-streamer.h`
- Target hooks: `target.h`

The implementation also depends on global optimization-mode decisions such as VRP/FRE execution and target-specific IPA target info hooks.

## Integration Points

- Inliner and IPA heuristics consume these summaries to rank inline candidates and specialization opportunities.
- IPA-CP shares jump-function information and known-argument facts with edge evaluation.
- Callgraph updates trigger insertion/duplication/removal hooks in `ipa_fn_summary_t` and `ipa_call_summary_t`.
- LTO/WPA uses the read/write hooks to move summaries between compile stages.
- Target back ends can contribute target-specific bits via `need_ipa_fn_target_info` and `update_ipa_fn_target_info`.
- Cleanup passes use `pass_ipa_free_fn_summary` and `ipa_fnsummary_cc_finalize()` to release state.

## Risks

- Predicate explosion is explicitly guarded by `max_size_time_table_size`; once exceeded, accounting becomes conservative by collapsing entries, which can reduce heuristic precision.
- Summary correctness depends on accurate remapping through cloning/inlining. Bugs in operand maps, aggregate offsets, or clause remapping can silently distort inliner cost models.
- The file mixes several approximation layers: estimated insn weights, profile frequencies, elimination probabilities, range reasoning, and loop predicates. Small inaccuracies can compound.
- LTO summary format drift is high risk; the reader treats a missing section as fatal, and malformed predicate/condition streams can break WPA/LTRANS compatibility.
- Temporary CFG annotations stored in `bb->aux` and `edge->aux` must be cleaned reliably; stale predicate objects would corrupt later passes.

## Test/Build Signals

- Debug/dump support is extensive: `ipa_dump_hints`, `ipa_dump_fn_summary`, `ipa_dump_fn_summaries`, and many `TDF_DETAILS` branches indicate intended inspection points.
- Internal consistency checks use `gcc_assert`, `gcc_checking_assert`, and `fatal_error`, especially around summary-table bounds, jump-function assumptions, and LTO stream validity.
- Pass registration names provide pipeline anchors: `"local-fnsummary"`, `"free-fnsummary"`, and `"fnsummary"`.
- LTO integration is explicit via `LTO_section_ipa_fn_summary`; build or bootstrap failures around that section are direct signals for serialization regressions.
- `ipa_fnsummary_cc_finalize()` exists specifically to support rerunning the compiler in one process, which is a signal that state leakage across compilations is a known concern.

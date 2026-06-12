# Research: sources/gcc/gcc/ipa-fnsummary.h

## Purpose

`ipa-fnsummary.h` declares the data model and public interfaces for GCC's interprocedural function-summary subsystem. It defines what the compiler records about functions and call edges for inlining and specialization: size, time, stack growth, parameter-change behavior, loop-derived hints, and context-sensitive predicates.

## Important APIs and Data Structures

- `enum ipa_hints_vals` / `ipa_hints`: bitmask reasons that make inlining or specialization attractive, including indirect-call devirtualization, loop-bound exposure, SCC penalties, cross-module penalties, hotness, and `builtin_constant_p` opportunities.
- `agg_position_info`: describes where a load/condition refers into an aggregate, including byte offset, aggregate-content mode, and by-reference status.
- `size_time_entry`: one predicate-conditioned size/time record with:
  - `exec_predicate`
  - `nonconst_predicate`
  - `size`
  - `time`
- `ipa_size_summary`: coarse per-function size and stack summary that survives for inline clones and streaming.
- `ipa_freqcounting_predicate`: pairs a predicate with a frequency for loop-hint aggregation.
- `ipa_fn_summary`: core per-function summary with:
  - inlinability and single-caller flags,
  - floating-point and target-specific bits,
  - estimated stack/time totals,
  - predicate conditions,
  - `size_time_table` and `call_size_time_table`,
  - loop-iteration and loop-stride predicate vectors,
  - `builtin_constant_p_parms`,
  - cached growth and SCC number.
- `ipa_fn_summary_t`: `fast_function_summary` wrapper with custom `insert`, `remove_callees`, and `duplicate` hooks.
- `ipa_call_summary`: per-call edge summary storing an optional predicate, `inline_param_summary` vector, statement size/time, loop depth, and whether the caller returns the callee result uncaptured.
- `ipa_call_summary_t`: `fast_call_summary` wrapper with edge-duplication logic.
- `ipa_call_estimates`: aggregate output of context-sensitive call estimation.
- `ipa_call_context` and `ipa_cached_call_context`: encode the clause space, inline parameter summaries, and known argument values used to estimate call cost and hints in a particular context.

Exported APIs include:

- `inline_analyze_function(...)`
- `compute_fn_summary(...)`
- `evaluate_properties_for_edge(...)`
- `estimate_ipcp_clone_size_and_time(...)`
- `ipa_merge_fn_summary_after_inlining(...)`
- `ipa_update_overall_fn_summary(...)`
- `ipa_free_fn_summary()`
- `ipa_free_size_summary()`
- `ipa_fnsummary_cc_finalize()`
- `refs_local_or_readonly_memory_p(...)`
- `points_to_local_or_readonly_memory_p(...)`
- `ipa_get_stack_frame_offset(...)`
- `ipa_remove_from_growth_caches(...)`
- dump helpers such as `ipa_dump_fn_summary(...)`

## Control Flow

The header encodes the lifecycle rather than executing it:

- A pass or hook creates summaries via the global `fast_function_summary` / `fast_call_summary` tables.
- `ipa_fn_summary::account_size_time(...)` accumulates raw observations into predicate-sensitive tables.
- Query-side code builds an `ipa_call_context` from edge facts and asks it to `estimate_size_and_time(...)`.
- Inlining and cloning trigger `duplicate(...)` hooks in the summary-table wrappers.
- Edge removal and node removal trigger cleanup through `remove_callees(...)` or table teardown.
- Post-inline maintenance uses `ipa_merge_fn_summary_after_inlining(...)` and `ipa_update_overall_fn_summary(...)` to keep the caller summary coherent.

The most important control-flow concept exposed here is that function cost is not a single scalar. It is a table indexed by predicates about constants, inlining state, and aggregate facts.

## Dependencies

Direct header dependencies are intentionally narrow:

- `sreal.h` for scaled real arithmetic in timing/frequency estimates.
- `ipa-predicate.h` for symbolic conditions and clause evaluation.

Type references tie the interface to broader GCC subsystems:

- `cgraph_node`, `cgraph_edge`, `symbol_table`
- `tree`
- `fast_function_summary`, `fast_call_summary`
- `inline_param_summary`
- `ipa_auto_call_arg_values`, `ipa_call_arg_values`

That means consumers need the callgraph, tree, and IPA propagation layers even though this header includes only the minimal predicate/numbering pieces itself.

## Integration Points

- IPA inlining uses `ipa_fn_summary` and `ipa_call_summary` as its main cost-model substrate.
- IPA-CP feeds `evaluate_properties_for_edge(...)` and `estimate_ipcp_clone_size_and_time(...)` through known argument values and jump-function-derived facts.
- Callgraph cloning infrastructure integrates through `duplicate(...)` hooks.
- LTO/WPA relies on the summary objects being streamable and clone-safe.
- Cross-module heuristics use `cross_module_call_p(...)` to distinguish true inter-unit calls from merged COMDAT/extern-inline cases.

## Risks

- The public data structures expose many mutable fields, so invariants such as table synchronization, predicate ownership, and stack/time consistency rely on disciplined use in the implementation.
- `call_size_time_table` is intentionally allocated only for call-heavy functions; consumers must respect that sparse-storage convention.
- Several fields reflect cached heuristics rather than exact truth, especially `growth`, `scc_no`, and loop-hint frequencies. Downstream users can overfit to approximations if they treat them as precise.
- Predicate ownership uses allocator-backed pointers in some locations and value objects in others; incorrect duplication/removal would risk leaks or stale references.

## Test/Build Signals

- The header exposes multiple dump and finalize entry points, which signals that the subsystem is expected to be inspected during bootstrap/debugging.
- `size_scale` and `max_size_time_table_size` are compile-time policy knobs that can surface in regression tests as changes in cost-model behavior.
- `cross_module_call_p(...)` embeds policy about COMDAT and merged extern inline nodes; cross-TU tests are likely to exercise that behavior.
- The custom summary-wrapper hooks (`insert`, `remove`, `duplicate`) are build-critical integration points because any callgraph mutation in IPA passes depends on them remaining consistent.

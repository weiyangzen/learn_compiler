# Research: sources/gcc/gcc/ipa-cp.cc

## Purpose

`ipa-cp.cc` implements GCC's IPA constant propagation pass. It analyzes call-site jump functions, propagates constants, aggregate fragments, polymorphic contexts, known bits, and value ranges across the call graph, estimates the optimization payoff of specializing functions, creates or requests clones when profitable, and stores reusable transformation summaries for later optimization and materialization stages.

## Important APIs and Data Structures

- Global allocators and pass state:
  - `object_allocator<ipcp_value<tree>> ipcp_cst_values_pool`
  - `object_allocator<ipcp_value<ipa_polymorphic_call_context>> ipcp_poly_ctx_values_pool`
  - `object_allocator<ipcp_value_source<tree>> ipcp_sources_pool`
  - `object_allocator<ipcp_agg_lattice> ipcp_agg_lattice_pool`
  - `overall_size`, `orig_overall_size`, `max_number_sweeps`, `clone_num_suffixes`
- Parameter and lattice accessors:
  - `ipa_get_parm_lattices`
  - `ipa_get_scalar_lat`
  - `ipa_get_poly_ctx_lat`
- Lattice/value operations:
  - `ipcp_lattice<>::is_single_const`, `set_to_bottom`, `set_contains_variable`, `add_value`, `print`
  - `ipcp_value<>::add_source`
  - `values_equal_for_ipcp_p(tree, tree)` plus the polymorphic-context overload
  - `ipcp_bits_lattice::{set_to_bottom,set_to_constant,meet_with,known_nonzero_p,print}`
  - `ipcp_vr_lattice::{init,meet_with,set_to_bottom,set_recipient_only,print}`
- Call-graph and propagation helpers:
  - `determine_versionability`
  - `ipcp_versionable_function_p`
  - `ipcp_cloning_candidate_p`
  - `build_toporder_info` / `free_toporder_info`
  - `propagate_constants_topo`
  - `propagate_constants_across_call` (used as the main transfer step)
  - `estimate_local_effects`
- Value extraction from jump functions:
  - `ipa_value_from_jfunc`
  - `ipa_context_from_jfunc`
  - `ipa_value_range_from_jfunc`
  - `ipa_agg_value_from_jfunc`
  - `ipa_push_agg_values_from_jfunc`
- Topological/SCC bookkeeping:
  - `template <typename valtype> class value_topo_info`
  - `class ipa_topo_info`
  - `value_topo_info<>::add_val`
  - `value_topo_info<>::propagate_effects`
- Clone decision and maintenance:
  - `decide_whether_version_node`
  - `identify_dead_nodes`
  - `purge_useless_callback_edges`
  - `ipcp_discover_new_direct_edges`
  - `edge_clone_summary` and `edge_clone_summary_t`
- Driver and pass registration:
  - `ipcp_generate_summary`
  - `ipcp_propagate_stage`
  - `ipcp_decision_stage`
  - `ipcp_store_vr_results`
  - `ipcp_driver`
  - `pass_ipa_cp`
  - `make_pass_ipa_cp`
  - `ipa_cp_cc_finalize`

## Control Flow

- Summary generation phase:
  - `ipcp_generate_summary()` registers IPA call-graph hooks, analyzes every function body with `ipa_analyze_node`, and analyzes static initializers with `ipa_analyze_var_static_initializer`.
  - This corresponds to the intraprocedural phase described in the file header: jump functions and parameter summaries are prepared before global propagation.
- Driver orchestration:
  - `ipcp_driver()` creates node/edge summaries, builds reduced postorder/topological call-graph info via `build_toporder_info`, then runs the propagation, decision, and result-storage stages in sequence.
  - Cleanup is explicit: topological buffers, edge clone summaries, transformation state, and auxiliary IPA structures are released before returning.
- Lattice initialization:
  - `ipcp_propagate_stage()` iterates all defined functions, computes versionability, allocates per-parameter lattice storage, and calls `initialize_node_lattices(node)`.
  - Initialization uses visibility, caller count, pre-existing parameter adjustments, optimization flags, and clone viability to choose among TOP-like, VARIABLE, or BOTTOM starting states.
  - `virt_call` markers are set on parameters that feed polymorphic indirect calls.
- Interprocedural propagation:
  - `propagate_constants_topo()` walks SCCs in reverse reduced postorder.
  - Within each SCC, a work stack is used until no `propagate_constants_across_call(cs)` call changes any in-SCC callee lattice.
  - After SCC stabilization, the pass estimates local effects, registers all discovered values into `value_topo_info`, and propagates along outgoing inter-SCC edges.
  - When checking is enabled, `ipcp_verify_propagated_values()` asserts that no scalar lattice remains in the implicit TOP state after propagation.
- Jump-function interpretation:
  - `ipa_value_from_jfunc()` resolves constant, pass-through, and ancestor jump functions into a single `tree` constant when possible.
  - `ipa_context_from_jfunc()` mirrors that logic for `ipa_polymorphic_call_context`, preserving or invalidating type information depending on the jump-function semantics.
  - `ipa_value_range_from_jfunc()` uses direct VR metadata or derives a range by combining caller transformation summaries with pass-through arithmetic.
  - `ipa_agg_value_from_jfunc()` and `ipa_push_agg_values_from_jfunc()` recover aggregate-field constants from caller scalar or aggregate state.
- Benefit propagation:
  - `value_topo_info<>::add_val()` runs Tarjan-style SCC discovery over value-source dependencies, producing a topologically sorted SCC list.
  - `propagate_effects()` accumulates local and propagated time/size impacts within each value SCC, then pushes those costs and benefits back to source values using edge frequencies and recursion-specific scaling knobs.
- Clone decision phase:
  - `ipcp_decision_stage()` performs up to `max_number_sweeps` passes over the topological node order.
  - For each versionable node, `decide_whether_version_node()` ranks scalar, aggregate, and context specialization opportunities by estimated benefit-to-size ratio.
  - It may create specialized clones for selected partial contexts and may also create an all-contexts clone if context-independent constants, devirtualization opportunities, or removable parameters justify it.
  - If cloning changes reachability within an SCC, `identify_dead_nodes()` marks obsolete originals dead, and `purge_useless_callback_edges()` removes stale callback edges after decisions are complete.
- Result export:
  - `ipcp_store_vr_results()` copies useful range and bit facts from propagated lattices into `ipcp_transformation` summaries for local nodes, merging bitmasks into value ranges when both are available.
- Pass registration:
  - `pass_ipa_cp` wires the summary generator, transformation summary serialization, function transformation hook, and `ipcp_driver()` into GCC's IPA pass framework.
  - The gate allows execution when `flag_ipa_cp && optimize` or under LTO.

## Dependencies

- Core GCC IR and infrastructure:
  - `tree`, GIMPLE headers, folding helpers, `tree-vrp`, `gimple-range`
  - call graph and symbol summary infrastructure: `cgraph.h`, `symbol-summary.h`, `symtab-clones.h`
  - IPA support: `ipa-cp.h`, `ipa-prop.h`, `ipa-fnsummary.h`, `ipa-utils.h`
  - profile/frequency and profitability infrastructure: `predict.h`, `sreal.h`, `ipa_size_summaries`
  - diagnostics, attributes, debug counters, string pool, callback metadata
- The file depends heavily on summary singletons such as:
  - `ipa_node_params_sum`
  - `ipa_edge_args_sum`
  - `ipcp_transformation_sum`
  - `ipa_size_summaries`
- Pass integration also assumes call graph utilities like `ipa_reduced_postorder`, `ipa_get_nodes_in_cycle`, and clone/materialization helpers elsewhere in GCC.

## Integration Points

- Consumes jump-function summaries produced by the IPA propagation framework and node analyses from `ipa_analyze_node`.
- Feeds clone requests and replacement maps into GCC call-graph cloning/materialization machinery rather than rewriting code directly in this file.
- Updates indirect edges to direct edges in specialized clones through `ipa_make_edge_direct_to_target`, then refreshes overall function summaries with `ipa_update_overall_fn_summary`.
- Persists value-range and bit facts into `ipcp_transformation` summaries so later optimization and transformation stages can consume them.
- Uses callback-edge cleanup after cloning because IPA-CP’s graph rewrites can invalidate callback assumptions maintained elsewhere in the call graph.

## Risks

- Correctness depends on subtle lattice-state distinctions: variable, bottom, recipient-only, and implicit-top handling interact across scalar, aggregate, bit, and range domains.
- Recursive SCC handling is complex at both node and value levels. The pass tracks self-generated recursive values and applies special scaling factors, so regressions in SCC bookkeeping could distort both propagation and profitability.
- `ipcp_lattice<>::add_value()` can force a lattice to BOTTOM when the per-parameter value-list limit is exceeded, intentionally trading precision for bounded memory/work. This can sharply reduce specialization quality on high-fanout sites.
- Range and bit propagation are intentionally conservative around unsupported types and deferred bitmask reflection; the code explicitly guards against `UNDEFINED` artifacts after bitmask application (see the PR 120048 comments).
- Clone profitability relies on profile quality and multiple heuristics (`cs_interesting_for_ipcp_p`, overall size caps, recursive frequency factors, partial training behavior). Poor or partial profiling can skew decisions even though the pass includes compensating logic.
- Externally visible nodes can start from VARIABLE assumptions when cloning is possible, meaning the pass relies on later all-context or partial clones to recover optimization opportunities without breaking ABI-visible semantics.

## Test/Build Signals

- Extensive dump support is built in:
  - `print_all_lattices`
  - per-stage `dump_file` messages
  - detailed profitability and callback-edge traces under `TDF_DETAILS`
- Defensive checking exists in several places:
  - `gcc_assert` and `gcc_checking_assert` on parameter bounds, SCC assumptions, type compatibility, and range support
  - `ipcp_verify_propagated_values()` under `flag_checking`
- Debug counters gate some propagated-result exports and value-driven cloning decisions:
  - `dbg_cnt(ipa_cp_bits)`
  - `dbg_cnt(ipa_cp_vr)`
  - `dbg_cnt(ipa_cp_values)`
- Build/runtime integration signals:
  - pass gate uses `flag_ipa_cp`, `optimize`, and `in_lto_p`
  - `ipcp_store_vr_results()` respects `flag_ipa_vrp` and `flag_ipa_bit_cp`
  - `ipcp_cloning_candidate_p()` and `determine_versionability()` honor optimization, size, visibility, and attribute constraints before any clone is attempted.

# Research: sources/gcc/gcc/ipa-inline.cc

## Purpose

`ipa-inline.cc` implements GCC's main interprocedural inlining policy layer. It decides when calls may be inlined, ranks profitable inline candidates, performs early local inlining over GIMPLE functions, runs the whole-program IPA inliner over the call graph, handles flattening and recursive inlining special cases, and removes or preserves speculative edges based on whether inlining or devirtualization still looks worthwhile.

## Important APIs and Data Structures

- Priority and profitability machinery:
  - `class inline_badness`
  - `edge_heap_t` / `edge_heap_node_t` backed by `fibonacci_heap`
  - `edge_badness(...)`
  - `estimate_edge_size`, `estimate_edge_growth`, `estimate_edge_time`, `estimate_edge_hints` from `ipa-inline.h`
- Global pass accounting state:
  - `overall_size`
  - `has_nonzero_ipa_profile`
  - `spec_rem`
- Inlinability and policy entry points:
  - `can_inline_edge_by_limits_p`
  - `can_early_inline_edge_p`
  - `want_early_inline_function_p`
  - `inline_account_function_p`
  - `speculation_useful_p`
- Transform-driving helpers:
  - `recursive_inlining`
  - `inline_small_functions`
  - `inline_always_inline_functions`
  - `early_inline_small_functions`
  - `inline_functions_by_afdo`
  - `flatten_function`
  - `inline_to_all_callers`
- Pass entry points and registration:
  - `early_inliner(function *)`
  - `ipa_inline()`
  - `pass_early_inline`
  - `pass_ipa_inline`
  - `make_pass_early_inline`
  - `make_pass_ipa_inline`

## Control Flow

- File-level policy split:
  - The header comment describes two distinct drivers: `pass_early_inline` for local SSA-stage inlining and `pass_ipa_inline` for whole-program greedy inlining.
  - Both drivers reuse the same call-graph summaries and legality checks, but they apply different thresholds and graph scopes.
- Early inlining flow:
  - `pass_early_inline::execute` calls `early_inliner(fun)`.
  - `early_inliner` first removes stale references, always tries `inline_always_inline_functions`, then either flattens the function immediately or iterates `early_inline_small_functions` plus `inline_functions_by_afdo`.
  - After each successful early-inline round it runs `optimize_inline_calls`, refreshes call-statement size/time summaries, and optionally recomputes overall function summaries for the next iteration.
  - AFDO-specific recursion is handled by `inline_functions_by_afdo`, which can inline along already inlined chains and resolve speculative calls before rewriting call statements.
- IPA inlining flow:
  - `pass_ipa_inline::execute` calls `ipa_inline()`.
  - `ipa_inline` resets per-node aux state, refreshes default inline-failure reasons for LTO graphs, flattens all `flatten`-annotated functions first, then calls `inline_small_functions`.
  - After greedy inlining it switches symtab state to `IPA_SSA_AFTER_INLINING`, removes unreachable/stale functions, and makes a second sweep to inline functions into all callers when that removes out-of-line copies profitably.
- Greedy small-function inliner:
  - `inline_small_functions` computes initial unit size and node growth summaries, builds a Fibonacci heap of candidate edges, and repeatedly extracts the lowest-badness edge.
  - Candidate maintenance is incremental: new edges created by inlining are added with `add_new_edges_to_heap`, and caller/callee key updates propagate through `update_caller_keys` and `update_callee_keys`.
  - Recursive candidates are diverted to `recursive_inlining`, which clones a master copy, inlines self-recursive calls until a size cap is hit, then removes the temporary clone tree.
- Legality and limits:
  - `can_inline_edge_by_limits_p` combines hard failures, caller growth limits, optimization-option compatibility, live-patching restrictions, and size/speed mismatches.
  - `can_early_inline_edge_p` adds SSA/body availability checks, coverage instrumentation compatibility, and cycle avoidance rules for `always_inline` functions.
- Speculation cleanup:
  - `speculation_useful_p` decides whether an indirect-call speculation still buys something through improved modref, `const`/`pure` knowledge, or likely inlining.
  - `resolve_noninline_speculation` removes speculation when the edge will not be inlined and the remaining direct-target guess no longer looks useful.

## Dependencies

- Core GCC infrastructure:
  - `cgraph.h`, `symbol-summary.h`, `tree-pass.h`, `gimple.h`, `gimple-ssa.h`, `tree-inline.h`
  - profiling and profitability support via `profile.h`, `sreal.h`, `fibonacci_heap.h`
- IPA summary producers and transformers:
  - `ipa-fnsummary.h`
  - `ipa-prop.h`
  - `ipa-cp.h`
  - `ipa-inline.h`
  - `ipa-utils.h`
  - transform hooks such as `inline_call`, `inline_transform`, and `clone_inlined_nodes`
- Other IPA analyses that influence profitability or speculation:
  - `auto-profile.h`
  - `ipa-modref-tree.h`
  - `ipa-modref.h`
  - `ipa-strub.h`
- Attribute and target-policy support:
  - `attribs.h`
  - `calls.h`
  - `asan.h`
  - `trans-mem.h`

## Integration Points

- Consumes size/time/call summaries built elsewhere:
  - `ipa_fn_summaries`
  - `ipa_call_summaries`
  - `ipa_size_summaries`
  - `edge_growth_cache`
- Delegates actual IR and graph rewriting to transform code:
  - `inline_call(...)`
  - `optimize_inline_calls(...)`
  - `clone_inlined_nodes(...)`
  - `inline_transform(...)`
- Coordinates with call graph lifecycle:
  - `symtab->remove_unreachable_nodes`
  - edge removal hooks for heap cleanup
  - clone creation/removal during recursive inlining
- Consumes modref knowledge in speculative-call decisions through `get_modref_function_summary(target)`.
- Pass placement is explicit: early inline runs as a GIMPLE pass with SSA required; IPA inline runs as an IPA pass and leaves `TODO_dump_symtab` for later stages.

## Risks

- Profitability is heuristic-heavy. Small shifts in `edge_badness`, growth estimation, or profile quality can cascade into materially different inlining plans.
- `can_inline_edge_by_limits_p` mixes correctness restrictions with profitability limits. Regressions here can either silently block optimizations or permit invalid cross-option inlining.
- Recursive inlining is particularly fragile because it redirects edges to a temporary master clone, invalidates growth caches, and later tears the clone tree back down.
- Speculative-call cleanup must keep summaries, caches, and heap keys synchronized. If one update path is missed, later decisions can be made on stale graph facts.
- Early inlining intentionally runs before whole-program knowledge is available. It can expose optimization wins, but it can also consume size budget or reshape the graph in ways later IPA passes must absorb.

## Test/Build Signals

- The file is instrumented for dump-driven validation:
  - `dump_file` traces for legality failures, recursive inlining, flattening, and speculation cleanup
  - `dump_printf_loc`/`dump_printf` messages under optimization and missed-optimization channels
- Defensive validation is pervasive:
  - `gcc_assert`
  - `gcc_checking_assert`
  - explicit inline-failure reason tracking via `report_inline_failed_reason`
- Build/runtime gating signals:
  - `flag_early_inlining`
  - `flag_no_inline`
  - `flag_auto_profile_inlining`
  - `flag_lto`
  - `optimize`
  - pass gates encoded in `pass_data_early_inline` and `pass_data_ipa_inline`
- There are no selftests in this file; the main verification surface is GCC's pass pipeline plus dump output and checking builds.

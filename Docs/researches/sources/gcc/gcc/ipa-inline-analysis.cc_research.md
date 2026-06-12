# Research: sources/gcc/gcc/ipa-inline-analysis.cc

## Purpose
`ipa-inline-analysis.cc` implements the analysis-side cost model used by GCC's inliner. It initializes inline-failure reasons, maintains caches for context-sensitive size/time estimates, computes per-edge and per-node growth metrics, and provides quick profitability predicates used by inlining heuristics.

## Important APIs/data structures
- Global caches
  `edge_growth_cache` stores `edge_growth_cache_entry` summaries per call edge.
  `node_context_cache` stores a single-entry context cache per callee through `node_context_summary`.
- `node_context_cache_entry`
  Holds `ipa_cached_call_context ctx`, cached `time`, `nonspec_time`, `size`, and `hints`.
- Cache lifecycle APIs
  `initialize_growth_caches`, `free_growth_caches`, `reset_node_cache`, `ipa_remove_from_growth_caches`.
- Inline status initialization
  `initialize_inline_failed` seeds `cgraph_edge::inline_failed` with coarse reasons such as indirect unknown call, missing body, or redefined extern inline.
- Cost estimation APIs
  `do_estimate_edge_time`, `do_estimate_edge_size`, `do_estimate_edge_hints`, `estimate_size_after_inlining`.
- Growth helpers
  `growth_data`, `do_estimate_growth_1`, `offline_size`, `estimate_growth`, `check_callers`, `growth_positive_p`.
- Hint synthesis
  `simple_edge_hints` derives flags like `INLINE_HINT_same_scc` and `INLINE_HINT_cross_module`.

## Control flow
The file's control flow centers on cached estimate production.

When the inliner needs edge cost:
- `do_estimate_edge_time` computes an `ipa_call_context` from edge predicates and argument values via `evaluate_properties_for_edge`.
- If `node_context_cache` is active, it reuses a cached estimate when the callee and context match; otherwise it recomputes using `ctx.estimate_size_and_time`, records the result, and updates hit/miss/clear counters.
- It then adds hotness-derived hints and, when `edge_growth_cache` is enabled, stores `time`, `nonspec_time`, encoded `size`, and encoded `hints` on the edge.

Other APIs layer on that:
- `do_estimate_edge_size`
  Reuses `do_estimate_edge_time` to fill the edge cache when available, otherwise computes size directly for early inlining.
- `do_estimate_edge_hints`
  Uses the same pattern for hints.
- `estimate_size_after_inlining`
  Combines caller summary size with `estimate_edge_growth` unless the edge predicate is known false.

Node-level growth analysis works in two passes:
- `estimate_growth`
  Traverses all callers and aliases through `do_estimate_growth_1`, summing inline growth and subtracting the removable offline copy size when appropriate.
- `growth_positive_p`
  First runs a cheaper lower-bound test using cached edge sizes or `min_size` approximations plus alias recursion through `check_callers`. If that quick screen is inconclusive, it falls back to a capped full traversal similar to `estimate_growth`.

Cache invalidation is explicit:
- `reset_node_cache` removes stale context estimates when a body changes.
- `ipa_remove_from_growth_caches` removes both callee context state and edge entries once an edge is inlined.
- `free_growth_caches` tears down caches and prints cache-efficiency statistics to dumps.

## Dependencies
- IPA summary infrastructure: `ipa_call_summaries`, `ipa_fn_summaries`, `ipa_size_summaries`
- Context-sensitive estimate machinery: `ipa_call_context`, `ipa_call_estimates`, cached predicates and argument-value tracking
- Callgraph and alias graph APIs: `cgraph_node`, `cgraph_edge`, `FOR_EACH_ALIAS`
- Profile and optimization metadata: `profile_count`, `maybe_hot_p`, `cross_module_call_p`, function attributes like `hot`
- GCC scalar types and helpers: `sreal`, `fast_call_summary`, `fast_function_summary`

## Integration points
- This file does not apply transformations itself; it feeds the inliner and related heuristics with cost/time/hint data.
- `initialize_inline_failed` establishes the baseline state consumed by later inlining-decision passes.
- The caches are coupled to mutation in `ipa-inline-transform.cc` via `ipa_remove_from_growth_caches` and other body-update operations.
- `estimate_growth` and `growth_positive_p` interact with node-removability policies, COMDAT behavior, and alias traversal, so they influence whole-program size heuristics rather than just local callsite choices.

## Risks
- Cache correctness is critical. If callers fail to invoke `reset_node_cache` or `ipa_remove_from_growth_caches` after mutating bodies/edges, the inliner could make decisions on stale estimates.
- `node_context_cache` is intentionally only a single-entry LRU per callee. That keeps it cheap but means context churn can degrade accuracy/performance balance depending on call patterns.
- `growth_positive_p` uses approximations and early exits; changing summary encodings or `min_size` semantics could skew profitability screens.
- Profile-based hotness handling deliberately disables size limits for some edges. If profile quality is inconsistent, the heuristics can become overly aggressive or conservative.

## Test/build signals
- The file keeps explicit cache hit/miss/clear counters and prints them in `free_growth_caches`, giving a direct runtime signal for heuristic/cache behavior.
- There are many `gcc_checking_assert` and `gcc_assert` checks around cached values, nonnegative size/time, and recomputation consistency under checking builds.
- Different code paths exist for cached mode and early-inliner uncached mode, so both paths matter for validation.
- Branches on AFDO/profile state and attribute-driven hotness indicate that profile-guided builds are a meaningful test surface.

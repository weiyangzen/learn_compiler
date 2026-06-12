# Research: sources/gcc/gcc/ipa-profile.cc

## Purpose
This source implements GCC’s IPA profile pass. It aggregates execution-count histograms from function CFG profiles, uses those histograms to derive hotness thresholds, reconstructs speculative direct-call targets for indirect calls using value-profile data, and propagates callgraph-level frequency/startup/exit classifications across local functions.

## Important APIs/data structures
- `struct histogram_entry`, global `histogram`, and `histogram_pool`: hold aggregated `(count, time, size)` buckets keyed by execution count.
- `histogram_hash` and `account_time_size`: deduplicate histogram buckets while accumulating estimated time and code size.
- `struct speculative_call_target`: carries a profiled `target_id` and its branch-probability weight.
- `class speculative_call_summary` and `class ipa_profile_call_summaries`: per-edge summaries attached to indirect calls; the summary object stores all tracked speculative targets, and the summary manager duplicates them when edges are cloned.
- LTO helpers: `ipa_profile_write_edge_summary`, `ipa_profile_write_summary`, `ipa_profile_read_edge_summary`, `ipa_profile_read_summary_section`, `ipa_profile_read_summary`.
- Frequency propagation helpers: `ipa_propagate_frequency_data`, `ipa_propagate_frequency_1`, `contains_hot_call_p`, `ipa_propagate_frequency`.
- Main pass entry points: `ipa_profile_generate_summary`, `ipa_profile`, `make_pass_ipa_profile`, and `ipa_profile_cc_finalize`.

## Control flow
The pass starts in `ipa_profile_generate_summary`. It walks every function with a GIMPLE body, scans each basic block, estimates instruction time/size, collects indirect-call value-profile histograms, and stores the top profiled targets into per-edge speculative summaries. In parallel it aggregates block execution counts into the global histogram.

During `ipa_profile`, that histogram is used to compute a minimum hot-count threshold based on `param_hot_bb_count_ws_permille`; in LTO mode the threshold is pushed back into the global hot-BB configuration. The pass then iterates all defined functions, inspects each indirect call’s speculative targets, resolves `profile_id` values to `cgraph_node`s, and decides whether to materialize speculative direct edges. It rejects targets that are too low probability, interposable/discardable in unsafe ways, argument-count incompatible, or inconsistent with known polymorphic target sets. Accepted targets are attached via `e->make_speculative`, and the caller’s overall function summary is refreshed.

After speculative edge creation, the pass propagates frequency attributes over the call graph in reverse postorder. `ipa_propagate_frequency` merges caller information to mark nodes hot, unlikely, executed once, startup-only, or exit-only, using profile counts when available and caller loop-depth information to avoid over-promoting nodes called from loops. A worklist-like aux-bit iteration continues until no further local callees need updates.

## Dependencies
- GIMPLE/CFG infrastructure: `gimple`, `gimple_stmt_iterator`, `basic_block`, instruction cost estimators.
- Profile/value-prof infrastructure: `profile_info`, `profile_count`, `histogram_value`, indirect-call profiling helpers, hot-BB threshold APIs.
- Callgraph and IPA summaries: `cgraph_node`, `cgraph_edge`, `ipa_call_summaries`, `ipa_update_overall_fn_summary`, `ipa_node_params_sum`, `ipa_edge_args_sum`.
- LTO serialization APIs and symtab encoder support.
- Devirtualization filtering through `possible_polymorphic_call_target_p` when indirect-call target sets carry polymorphic information.

## Integration points
- The pass is registered as `profile_estimate` via `pass_ipa_profile`, with summary generation/write/read hooks wired into GCC’s IPA pass framework.
- It consumes value-profile results produced by earlier local profiling/transformation passes (`gimple_ic_transform` comments are referenced explicitly).
- It updates callgraph structure by creating speculative direct edges and refreshing overall function summaries.
- Hotness and startup/exit flags affect later inlining heuristics, code placement, and section assignment such as `.text.hot`, `.text.unlikely`, `.text.startup`, and `.text.exit`.
- `ipa_profile_cc_finalize` resets static state so GCC can safely rerun in the same process.

## Risks
- Histogram-derived hotness is global and approximate; missing units outside non-LTO builds reduce completeness and can bias thresholds.
- Speculative edge creation depends on stable `profile_id` mapping and summary serialization. Corruption or mismatch here would misdirect speculative calls.
- `check_argument_count` is intentionally conservative when parameter summaries are missing, which avoids false negatives but may admit less-vetted speculation.
- Frequency propagation can be overly conservative with profile feedback, and it relies on caller classifications plus loop-depth summaries; stale or missing summaries may limit promotion quality.
- The pass owns global static state (`histogram`, `histogram_pool`, `call_sums`) and must release/reset it correctly to avoid cross-run contamination.

## Test/build signals
- Build-level signals include successful registration of the IPA pass and clean compilation of summary read/write hooks.
- Regression coverage should include PGO and LTO scenarios, especially cross-partition speculative indirect-call resolution and summary streaming.
- Useful behavioral tests include hot/cold threshold calculation, startup/exit propagation, executed-once classification for non-loop callers, and rejection of mismatched or impossible speculative targets.
- Dump-file output is a strong signal here: the pass emits histogram summaries, speculative-target diagnostics, and frequency-promotion traces that can be checked in focused compiler tests.

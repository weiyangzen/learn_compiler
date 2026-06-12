# Research: sources/gcc/gcc/predict.cc

## Purpose
`predict.cc` is GCC’s branch prediction and profile-estimation engine. It stores heuristic predictions, combines them into edge probabilities, estimates or repairs basic-block counts, classifies hot/cold code, and exposes several pass entry points that propagate branch-probability knowledge through GIMPLE and RTL.

## Important APIs/Data Structures
- `predictor_info[]`: table generated from `predict.def` that gives each predictor a name, hitrate, and flags.
- `edge_prediction`: linked-list node used to attach predictor/probability pairs to GIMPLE CFG edges.
- `bb_predictions`: `hash_map<const_basic_block, edge_prediction *>` storing pending edge predictions per source block.
- `expected_value` and `ssa_expected_value`: cache expected SSA values during tree-level reasoning.
- Public APIs include `maybe_hot_count_p`, `maybe_hot_bb_p`, `maybe_hot_edge_p`, `rtl_predict_edge`, `gimple_predict_edge`, `predict_edge_def`, `tree_estimate_probability`, `rebuild_frequencies`, `force_edge_cold`, `compute_function_frequency`, and `handle_missing_profiles`.
- Pass classes: `pass_profile`, `pass_strip_predict_hints`, and `pass_rebuild_frequencies`.

## Control Flow
- The file builds a predictor table from `predict.def`, then uses it both for debug naming and probability lookup.
- GIMPLE prediction starts in `tree_estimate_probability`: it connects infinite loops to exit, creates preheaders, computes post-dominators, optionally marks unlikely blocks, allocates prediction caches, emits BB-level predictions, predicts loops, predicts individual blocks, combines predictions per block, and finally estimates frequencies if real profile data is absent.
- `tree_bb_level_predictions` scans statements for noreturn calls, cold callees, recursive calls, and explicit `GIMPLE_PREDICT` nodes, then pushes predictions backwards onto paths leading to those sites.
- `combine_predictions_for_bb` prunes duplicates, handles non-binary CFGs specially, applies “first match” predictors when flagged, otherwise combines evidence with Dempster-Shaffer-style arithmetic, and writes final edge probabilities.
- `estimate_bb_frequencies` marks unlikely regions, identifies DFS backedges, computes loop-local frequencies first, propagates frequencies across the CFG, scales them into `profile_count`, and updates function-level frequency classification.
- Recovery paths include `handle_missing_profiles` for missing COMDAT/external profiles and `rebuild_frequencies` for inconsistent or partially initialized CFG profile state.

## Dependencies
- Uses both RTL and tree/GIMPLE layers through headers such as `rtl.h`, `gimple.h`, `tree-cfg.h`, `gimple-predict.h`, `cfganal.h`, `profile.h`, `cfgloop.h`, `tree-ssa-loop-niter.h`, and `tree-scalar-evolution.h`.
- Interacts with IPA state via `cgraph.h` and `ipa-utils.h`.
- Relies on `coverage.h` and `profile-count` abstractions for count/probability quality tracking.
- Uses diagnostics and dump infrastructure through `diagnostic-core.h` and `gimple-pretty-print.h`.
- Pulls predictor definitions from `predict.def`, making that file a hard data dependency.

## Integration Points
- Supplies helper APIs used by optimization and expansion code to decide hot/cold behavior and speed-vs-size policy.
- Pass factories `make_pass_profile`, `make_pass_strip_predict_hints`, and `make_pass_rebuild_frequencies` integrate the logic into the GIMPLE pass pipeline.
- The RTL side uses REG notes (`REG_BR_PRED`, `REG_BR_PROB`) so later RTL passes can consume predicted branch probabilities.
- Tree passes can emit `GIMPLE_PREDICT` nodes or builtins such as `__builtin_expect`; this file both consumes and later strips those hints.
- Function-level outcomes update `cgraph_node` frequency metadata, affecting IPA heuristics and cold/hot partitioning.

## Risks
- Prediction quality depends on many layered heuristics; duplicate, contradictory, or stale predictions can skew CFG probabilities if pruning or combination logic regresses.
- Several code paths explicitly tolerate inconsistent or uninitialized profile data. That makes the file robust, but also means silent fallback behavior can mask upstream profile-maintenance bugs.
- Frequency propagation across loops is approximate and capped, so changes to loop structure or irreducible CFG handling can materially alter optimization decisions.
- The same module spans profile reading, guessed profiles, IPA metadata, and RTL note maintenance; regressions can surface far from the local edit point.

## Test/Build Signals
- Contains `CHECKING_P` selftests (`predict_cc_tests`, `test_prediction_value_range`) that validate predictor probabilities generated from `predict.def`.
- Pass names and timevars provide pipeline signals: `"profile_estimate"` / `TV_BRANCH_PROB`, `"*strip_predict_hints"` / `TV_BRANCH_PROB`, and `"rebuild_frequencies"` / `TV_REBUILD_FREQUENCIES`.
- Many functions emit detailed dump output when `dump_flags & TDF_DETAILS`, which is an explicit debugging signal for profile estimation and repair.
- The file is designed to operate differently depending on `PROFILE_READ`, `PROFILE_ABSENT`, and `PROFILE_GUESSED`, so build/test scenarios with and without profile feedback exercise materially different paths.

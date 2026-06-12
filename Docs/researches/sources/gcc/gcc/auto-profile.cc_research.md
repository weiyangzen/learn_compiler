# Research: sources/gcc/gcc/auto-profile.cc

## Purpose
`auto-profile.cc` implements GCC's AutoFDO pipeline for reading sampled profile data, reconciling it with the current translation unit and call graph, and projecting that data onto GIMPLE CFGs and IPA decisions. The file covers profile ingestion, profile/model normalization, early inline and value-profile support, offlining of mismatched or cross-TU inline instances, and the `afdo` / `afdo_offline` IPA passes that make the profile available to later optimization stages.

## Important APIs/Data Structures
- `maybe_hot_afdo_count_p(profile_count)`: classifies AFDO counts against the global `afdo_hot_bb_threshold`.
- `stmt_loc_used_by_debug_info(gimple *)`: filters statements whose source locations are meaningful for AutoFDO matching.
- `autofdo::edge_info`: temporary per-edge annotation state stored through `edge->aux` while propagating counts before final edge probabilities exist.
- `autofdo::decl_lineno` and `inline_stack`: represent a source location plus inline chain, with the leaf frame at index 0.
- `autofdo::count_info`: stores sampled execution count plus indirect-call target counts for a matched source position.
- `autofdo::summary_info`: owns global profile summary metadata read from the gcov/AFDO file, including percentiles used for thresholds.
- `autofdo::string_table`: interns profiled symbol names and file names, resolves name/file indexes, handles original-vs-clone name mapping, and can look up `cgraph_node` instances.
- `autofdo::function_instance_descriptor`: file-name plus symbol-name key for uniquely identifying a profiled function instance.
- `autofdo::function_instance`: core hierarchical profile node. It stores total/head counts, per-position counts, nested callsite instances, realization/offlining state, and utilities for matching against the current IR.
- `autofdo::autofdo_source_profile`: top-level map from descriptors to `function_instance` objects, with lookup/update methods used by annotation and early inline logic.
- Global state: `afdo_summary_info`, `afdo_string_table`, `afdo_source_profile`, `afdo_profile_info`, `timestamp_info_map`, and `afdo_count_scale`.
- Exported entry points in the header-facing surface:
  - `read_autofdo_file()`
  - `end_auto_profile()`
  - `afdo_callsite_hot_enough_for_early_inline(cgraph_edge *)`
  - `afdo_vpt_for_early_inline(cgraph_node *)`
  - `remove_afdo_speculative_target(cgraph_edge *)`
  - `make_pass_ipa_auto_profile()`
  - `make_pass_ipa_auto_profile_offline()`

## Control Flow
1. Startup/profile load:
   `read_autofdo_file()` selects the default profile file if needed, allocates a `gcov_summary`, initializes its coarse fields, and delegates to `autofdo::read_profile()`. The profile reader populates the summary, string table, and `autofdo_source_profile` forest of `function_instance` objects.
2. Translation-unit normalization:
   `pass_ipa_auto_profile_offline::execute()` calls `read_autofdo_file()` and, if profile data exists, invokes `autofdo_source_profile::offline_external_functions()`. That routine:
   - builds rename maps for cloned or DWARF-only names,
   - scans defined functions to determine which profiled names are visible in the current TU,
   - matches profiled top-level instances to `cgraph_node`s,
   - merges duplicates,
   - removes or offlines instances not available in this TU,
   - strips cross-module inlined callees that cannot be realized locally.
3. Early-inline support:
   `afdo_callsite_hot_enough_for_early_inline()` queries callsite total count and classifies it as hot/cold.
   `afdo_vpt_for_early_inline()` walks a node's indirect calls, computes a basic-block level count from source-mapped statements, merges in profiled indirect-call target histograms via `update_inlined_ind_target()`, and delegates speculative promotion to `afdo_vpt(...)`.
   `remove_afdo_speculative_target()` removes a target from profile state after successful early speculation/inlining so it is not applied twice later.
4. Main AFDO annotation pass:
   `pass_ipa_auto_profile::execute()` calls `autofdo::auto_profile()`. That function aborts if the symbol table is finalized or no profile was loaded, initializes node maps, publishes `profile_info`, and first calls `offline_unrealized_inlines()` to remove profiled inline instances that were not reproduced in the current compilation. It then iterates all functions with bodies, fixes local CFG issues if needed, calls `afdo_annotate_cfg()`, recomputes function frequency, rebuilds callgraph edges, and frees dominance state.
5. Cleanup:
   `end_auto_profile()` deletes the global profile/string/summary objects and clears `profile_info`.

## Dependencies
- Backend/CFG and function infrastructure through `backend.h`, `basic-block.h`, `cfgloop.h`, `tree-cfg.h`, `tree-cfgcleanup.h`, `pass_manager.h`.
- GIMPLE/SSA/IPA machinery through `gimple.h`, `gimple-iterator.h`, `ssa.h`, `tree-into-ssa.h`, `cgraph.h`, `ipa-cp.h`, `ipa-prop.h`, `ipa-fnsummary.h`, `ipa-inline.h`, `tree-inline.h`.
- Profile and coverage formats through `gcov-io.h`, `profile.h`, `predict.h`, `value-prof.h`, `sreal.h`.
- Diagnostics/output support through `diagnostic-core.h`, `tree-pretty-print.h`, `gimple-pretty-print.h`, `output.h`.
- Language hooks and symbol naming via `langhooks.h`.
- Relies on GCC globals and pass infrastructure such as `symtab`, `cfun`, `dump_file`, `profile_info`, `flag_auto_profile`, `flag_value_profile_transformations`, and `current_function_decl`.

## Integration Points
- Consumed by early inlining and speculative indirect-call promotion through the header-declared APIs.
- Publishes profile data into standard GCC profile structures rather than inventing a separate optimization pipeline, so later passes can use normal block/edge counts and cgraph frequencies.
- Uses `cgraph_node` / `cgraph_edge` extensively to reconcile sampled profile instances with IPA clones, inlined bodies, and final callgraph state.
- `auto_profile()` updates per-function CFG annotation and then triggers `cgraph_edge::rebuild_edges()`, so later IPA/tree passes see the post-AFDO graph.
- The offlining path is critical for LTO and cross-translation-unit training scenarios: it preserves usable profile by converting profiled inline instances back into offline/top-level forms where possible.

## Risks
- Source-location encoding is intentionally compact: combined locations use 16 bits for line delta and 16 bits for discriminator. Large line deltas or discriminators emit warnings and can reduce matching precision.
- Matching depends on debug-loc fidelity and symbol-name normalization. Clones, DWARF-vs-assembler naming, or missing inline scope information can cause profile mismatches or aggressive offlining.
- `afdo_vpt_for_early_inline()` explicitly notes a quadratic walk over statements in each indirect-call basic block; this is a scalability risk on large functions with many indirect calls.
- Global singleton state (`afdo_source_profile`, `afdo_string_table`, `afdo_summary_info`, `profile_info`) means lifecycle ordering matters; callers must load before use and call `end_auto_profile()` when finished.
- The file heavily mutates profile forests while matching and offlining. Duplicate-name handling and descriptor renaming are correctness-sensitive, especially when multiple static functions collide in names.
- Hotness classification depends on external threshold initialization in the loaded summary. A bad threshold or malformed profile can misguide early inlining.

## Test/Build Signals
- The file defines two pass descriptors:
  - `pass_data_ipa_auto_profile` with timevar `TV_IPA_AUTOFDO`
  - `pass_data_ipa_auto_profile_offline` with timevar `TV_IPA_AUTOFDO_OFFLINE`
- Both passes gate on `flag_auto_profile`, making build/runtime enablement visible through GCC pass flags rather than ad hoc hooks.
- The implementation contains extensive `dump_file` tracing for rename handling, matching, hot/cold decisions, and unrealized-inline cleanup, indicating that dump-based validation is an expected debugging/test signal.
- Assertions and checking hooks (`gcc_checking_assert`, `gcc_assert`) are present in the profile model and offlining flow, so checking builds can catch mismatched worklist/lifecycle assumptions.

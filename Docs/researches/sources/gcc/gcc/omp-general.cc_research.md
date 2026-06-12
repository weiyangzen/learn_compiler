# Research: sources/gcc/gcc/omp-general.cc

## Purpose
`omp-general.cc` is the implementation backbone behind `omp-general.h`. It centralizes middle-end utilities that multiple GCC stages reuse for OpenMP/OpenACC semantics: clause lookup, loop canonicalization, barrier construction, vector-width queries, context-selector validation and scoring, early/late variant resolution, OpenACC routine metadata handling, address-expression tokenization, loop transformations such as tile/unroll lowering, nested selector merging, and duplicate map-clause cleanup.

## Important APIs/data structures
- `enum omp_requires omp_requires_mask`
  Global accumulator for `omp requires` state used across compilation.
- Clause/language helpers
  `omp_find_clause`, `omp_is_allocatable_or_ptr`, `omp_check_optional_argument`, `omp_mappable_type`, and `omp_privatize_by_reference` are low-level semantic queries used broadly by front ends and lowering passes.
- Loop analysis and normalization
  `omp_adjust_for_condition`, `omp_get_for_step_from_incr`, and `omp_extract_for_data` normalize loop comparisons, steps, scheduling, collapse, ordered clauses, non-rectangular nests, and derived iteration types into `omp_for_data`.
- Runtime helper
  `omp_build_barrier` creates a GIMPLE call to either `GOMP_barrier` or `GOMP_barrier_cancel`.
- Combined/nested construct discovery
  `find_combined_omp_for` and `find_nested_loop_xform` traverse tree bodies to locate nested loop constructs while tracking intervening nontrivial statements.
- Target capability queries
  `omp_max_vf` and `omp_max_simt_vf` query host/offload vectorization limits, using target hooks plus `OFFLOAD_TARGET_NAMES`.
- Context-selector subsystem
  This is the largest subsystem in the file. It includes:
  `omp_context_name_list_prop`, `omp_check_context_selector`, `omp_mangle_variant_name`, `omp_check_for_duplicate_variant`, `omp_mark_declare_variant`, selector comparison helpers, score computation, matching, dynamic-selector detection, candidate sorting, and the public resolution entry points (`omp_declare_variant_candidates`, `omp_metadirective_candidates`, `omp_get_dynamic_candidates`, `omp_early_resolve_metadirective`, `omp_resolve_variant_construct`).
- OpenACC routine metadata subsystem
  `oacc_launch_pack`, `oacc_replace_fn_attrib_attr`, `oacc_replace_fn_attrib`, `oacc_set_fn_attrib`, and related helpers encode launch dimensions into function attributes and runtime arguments.
- Address tokenizer subsystem in `namespace omp_addr_tokenizer`
  Recursive-descent parsing of tree expressions into `omp_addr_token` vectors, plus `omp_access_chain_p`, `omp_accessed_addr`, and `omp_parse_expr`.
- Loop transformation subsystem
  `omp_loop_number_of_iterations`, `omp_apply_tile`, and `omp_maybe_apply_loop_xforms` lower OpenMP `tile` and `unroll` constructs into transformed loop nests and explicit control flow.
- Selector merging and map cleanup
  `omp_merge_context_selectors` merges nested `begin declare variant` selectors, and `omp_remove_duplicate_maps` deduplicates or combines matching map clauses.

## Control flow
Several major control-flow paths dominate the file:

1. Loop extraction path
   `omp_extract_for_data` starts from a `gomp_for`, scans clauses, sets defaults, normalizes schedule/chunk behavior, detects collapse/tile/ordered/non-rectangular cases, derives loop steps and adjusted bounds, and computes a suitable iterator type. This creates a normalized description consumed later by lowering.

2. Context-selector validation and resolution path
   Front ends build selector trees, then `omp_check_context_selector` validates duplicate selector sets, illegal property combinations, forbidden `simd` usage, unsupported parameter references, and unknown properties. Later, `omp_context_selector_matches` and score-computation helpers compare selectors against the current compilation context, including offload/device traits and construct nesting. Candidate collection functions gather possible variants, `omp_get_dynamic_candidates` filters and sorts them, and callers either resolve immediately or keep a dynamic chain for later lowering.

3. OpenACC attribute path
   `oacc_set_fn_attrib` scans loop/routine clauses, extracts dimension settings, pushes non-constant values into argument lists with encoded launch tags, and stores the static shape as a function attribute. Later OpenACC lowering reads that attribute rather than re-deriving clause semantics.

4. Address parsing path
   `omp_parse_expr` recursively tokenizes structured references by first peeling access methods, then classifying the base as a declaration, structured component chain, or arbitrary expression. The resulting token vector is consumed by clause expansion and gimplification code that need a stable view of how an address is formed.

5. Loop transformation path
   `omp_maybe_apply_loop_xforms` recursively lowers nested `OMP_TILE` and `OMP_UNROLL` constructs. It first resolves generated loops from inner transforms, moves canonical loops outward as needed, then applies tile/unroll rewriting. `omp_apply_tile` rewrites loop init/cond/incr vectors, creates temporaries and labels, and synthesizes explicit inner-loop control flow.

6. Cleanup/normalization path
   `omp_merge_context_selectors` combines nested selector contexts according to OpenMP rules, and `omp_remove_duplicate_maps` performs front-end-time or gimplifier-time deduplication with slightly different legality rules.

## Dependencies
- Heavy dependence on GCC core infrastructure: trees, GIMPLE/SSA, CFG/block data, target hooks, diagnostics, attribute handling, folding, language hooks, symbol tables, dump support, and vector/hash utilities.
- Includes many GCC headers: `backend.h`, `target.h`, `tree.h`, `gimple.h`, `ssa.h`, `fold-const.h`, `langhooks.h`, `attribs.h`, `gimplify.h`, `cgraph.h`, `tree-pass.h`, `omp-device-properties.h`, `opts.h`, `tree-pretty-print.h`, and others.
- Uses environment variables and configured offload metadata, especially `OFFLOAD_TARGET_NAMES`, to model possible device contexts.
- Depends on OpenMP/OpenACC runtime constants and builtin declarations, including `BUILT_IN_GOMP_BARRIER` and `GOMP_LAUNCH_PACK`.

## Integration points
- Front ends:
  Parse-time selector creation/validation, `declare variant` registration, and early metadirective resolution flow through this file.
- Gimplifier:
  Uses loop extraction, map deduplication, address tokenization, and often performs early variant resolution; unresolved cases are transformed into a late-resolution-friendly form.
- OpenMP/OpenACC lowering passes:
  Consume `omp_for_data`, barrier helpers, transformed loop nests, and OpenACC function attributes.
- Offload/device-lowering passes:
  Use late variant resolution and offload-aware context matching.
- Language front ends:
  Supply behavior through `lang_hooks` for optional arguments, allocatable/pointer semantics, and privatization-by-reference.

## Risks
- This file is highly phase-sensitive. Many functions behave differently during parsing, gimplification, or late resolution, and several branches intentionally return conservative answers when context is incomplete. Misusing them outside the intended phase can cause silent misresolution rather than obvious failures.
- Variant scoring is subtle. The code distinguishes matchability, scorability, dynamic selectors, strict subset relationships, and incomplete context. Regressions here can select the wrong variant without triggering a compile-time error.
- Loop rewriting for `tile`/`unroll` mutates tree vectors and synthesizes explicit control flow. Small mistakes can break canonicality, CFG consistency, or semantics for pointer loops and non-rectangular nests.
- Offload/device matching partially depends on environment strings and configured property blobs, so test coverage needs to include offload-enabled builds to catch context bugs.
- Duplicate map removal intentionally behaves differently in front-end and gimplifier passes. Simplifying that logic without preserving the flag semantics would risk removing clauses that must survive until later lowering.

## Test/build signals
- The breadth of the file means build signals are distributed:
  successful OpenMP/OpenACC parser builds, gimplifier builds, and later device/offload lowering all exercise different slices.
- High-value regression signals include:
  OpenMP `declare variant` and `metadirective` tests,
  offload-target selection tests,
  loop collapse/non-rectangular/tile/unroll lowering tests,
  OpenACC routine/launch-dimension tests,
  map-clause deduplication tests,
  and any dump-based checks that validate chosen variants or transformed loop shapes.
- There are numerous `gcc_assert` and `gcc_unreachable` guards throughout the implementation. In checking builds these provide strong invariants around loop shape, selector structure, and resolution phase; assertion failures would be an important early warning for integration mistakes.

# Research: sources/gcc/gcc/omp-general.h

## Purpose
`omp-general.h` is the shared contract for GCC middle-end support code that processes OpenMP, OpenACC, and related directive families across parsing, gimplification, lowering, and later resolution. It defines the core data structures for loop analysis, metadirective/variant selection, mapper bookkeeping, address tokenization, and OpenACC launch metadata, then exposes the utility functions implemented in `omp-general.cc`.

## Important APIs/data structures
- `enum oacc_loop_flags`
  Bitmask describing OpenACC loop semantics such as sequential/auto/independent execution, tiling, reduction, and explicit gang/worker/vector dimensions.
- `struct omp_for_data_loop`
  Normalized representation of one loop in an OpenMP/OpenACC loop nest: index variable `v`, bounds `n1`/`n2`, `step`, optional non-rectangular coefficients `m1`/`m2`, comparison code, outer-loop distance, and whether outer loops reference it.
- `struct omp_for_data`
  Aggregate descriptor for a parallel loop nest. It carries scheduling data, collapse/ordered metadata, tiling, temporary-clause flags, non-rectangular loop bookkeeping, computed iteration helpers, and the array of `omp_for_data_loop` records.
- `typedef score_wide_int`
  Fixed-width wide integer used for scoring selector matches in metadirective and declare-variant resolution while remaining GC-friendly.
- `struct GTY(()) omp_variant`
  Candidate variant record used during early and late selector resolution. Holds selector tree, alternative target, optional common body, computed score, and flags for dynamic, matchable, and scorable state.
- Context-selector macros
  `OMP_TSS_*`, `OMP_TS_*`, and `OMP_TP_*` macros abstract a multilevel `TREE_LIST` encoding of selector sets, selectors, scores, and properties. They are foundational because nearly all selector validation and scoring code depends on them.
- `enum omp_requires` and `omp_requires_mask`
  Internal representation of `omp requires` state, including atomic default memory order, unified address/shared memory, reverse offload, dynamic allocators, and target/self-map usage bits.
- `template <typename T> struct omp_name_type` and `omp_mapper_list`
  Hash-based support for mapper deduplication keyed by `(name,type)` pairs, used when collecting OpenMP mapper functions.
- `namespace omp_addr_tokenizer`
  Defines token kinds and `omp_addr_token`, the compact parsed representation of structured address expressions used by clause expansion and gimplification.

Key function families:
- Loop normalization: `omp_adjust_for_condition`, `omp_get_for_step_from_incr`, `omp_extract_for_data`, `omp_loop_number_of_iterations`, `omp_maybe_apply_loop_xforms`.
- Runtime and vector helpers: `omp_build_barrier`, `omp_max_vf`, `omp_max_simt_vf`.
- Context selector construction/validation/resolution: `make_trait_*`, `omp_check_context_selector`, `omp_mangle_variant_name`, `omp_check_for_duplicate_variant`, `omp_mark_declare_variant`, `omp_context_selector_matches`, `omp_merge_context_selectors`, `omp_declare_variant_candidates`, `omp_metadirective_candidates`, `omp_get_dynamic_candidates`, `omp_early_resolve_metadirective`, `omp_resolve_variant_construct`, `omp_dynamic_cond`.
- OpenACC routine metadata: `oacc_launch_pack`, `oacc_replace_fn_attrib*`, `oacc_set_fn_attrib`, `oacc_verify_routine_clauses`, `oacc_build_routine_dims`, `oacc_get_fn_attrib`, `offloading_function_p`, `oacc_get_fn_dim_size`, `oacc_get_ifn_dim_arg`.
- Clause and expression helpers: `omp_find_clause`, `omp_is_allocatable_or_ptr`, `omp_check_optional_argument`, `omp_mappable_type`, `omp_privatize_by_reference`, `omp_build_component_ref`, `omp_parse_expr`, `omp_access_chain_p`, `omp_accessed_addr`, `omp_remove_duplicate_maps`.

## Control flow
The header implies several distinct pipelines:
1. Front ends build selector trees with `make_trait_*`, then validate them through `omp_check_context_selector`.
2. Loop constructs are normalized with `omp_extract_for_data` and related helpers before OpenMP/OpenACC lowering decides schedules, collapse handling, or transformations.
3. Variant resolution gathers `omp_variant` candidates, scores them against the current compilation/offload context, and either resolves early or emits data for late resolution.
4. OpenACC routine clauses are translated into function attributes and launch arguments so target-specific lowering can consume a stable representation.
5. Clause expansion and gimplification use the address tokenizer APIs to reason about structured references and sibling-list mapping.

This is not one coherent algorithm so much as the shared semantic toolbox that the rest of GCC’s OpenMP/OpenACC pipeline depends on.

## Dependencies
- Includes GCC/OpenMP headers: `gomp-constants.h`, `omp-api.h`, `omp-selectors.h`.
- Uses core GCC IR/data types such as `tree`, `gimple`, `gomp_for`, `location_t`, `poly_uint64`, `vec`, `hash_set`, `dump_flags_t`, and GTY/GC-aware types.
- Depends on target/runtime concepts such as vectorization widths, OpenACC launch dimensions, and OpenMP context trait enumerations.
- Several declarations are explicitly language-hook driven (`omp_is_allocatable_or_ptr`, `omp_check_optional_argument`, `omp_privatize_by_reference`), so front-end implementations are part of the contract.

## Integration points
- Front ends use the selector constructors and validators while parsing `metadirective`, `declare variant`, and `begin declare variant`.
- Gimplification and OpenMP lowering use the loop and clause helpers to convert trees into canonical middle-end forms.
- Offload-aware code generation queries the vector-width helpers and OpenACC attribute helpers.
- Later OpenMP device-lowering passes use the dynamic candidate and late-resolution APIs.
- Expression tokenization feeds clause expansion in C/C++ and sibling-list handling in gimplification across multiple languages.

## Risks
- The selector representation is macro-heavy and encoded as nested `TREE_LIST`s, so misuse can silently produce structurally valid but semantically wrong selectors.
- `omp_for_data` and `omp_for_data_loop` contain many mutually-dependent fields; partial initialization or stale assumptions about `collapse`, `ordered`, or non-rectangular loops can miscompile loop lowering.
- Several APIs depend on phase-sensitive semantics: parse time vs gimplification vs late resolution. Calling them in the wrong phase can yield incomplete or intentionally conservative answers.
- The template/hash utilities use `void_node` as a stand-in for missing names, which is practical but easy to misread if a caller assumes `NULL_TREE` is preserved.

## Test/build signals
- The header’s breadth means breakage often shows up as compile errors in many OpenMP/OpenACC subsystems rather than locally.
- Strong build signals include successful compilation of GCC OpenMP/OpenACC front ends and middle-end passes, plus tests covering metadirective resolution, `declare variant`, loop collapse/tile/unroll, OpenACC routine clauses, and mapper/map-clause deduplication.
- Because many declarations are phase-sensitive, good regression coverage requires both front-end parsing tests and executable lowering/runtime tests.

# Chunk Research: chunk_f2479997fc5f_0002

Source path: `sources/llvm-project/polly/lib/External/isl/isl_test.c`
Line range: 8429-10797

## Scope

This chunk is the final section of `isl_test.c`. It starts in the closing body of the affine evaluation tests and continues through the executable test registry and `main`. The code is a regression and API conformance test driver for isl objects: sets, maps, affine expressions, AST generation, schedule trees, tiling, dual/coefficients, vertices/chambers, and option-dependent behavior.

## APIs And Test Surfaces Defined Here

- Evaluation/output:
  - `test_eval` wraps earlier chunk functions `test_eval_1`, `test_eval_2`, `test_eval_3`, and the tail of `test_eval_aff`.
  - `output_tests`, `test_output_set`, `test_output_ma`, `test_output_mpa`, and `test_output` validate set/multi-affine/multi-piecewise-affine string printing, reparsing, and C-format `isl_pw_aff` printing.
  - `test_sample` validates `isl_basic_set_sample` on a high-coefficient nontrivial basic set by checking non-emptiness and subset relation.
  - `test_empty_projection`, `test_slice`, `test_eliminate`, `test_deltas_map`, and `test_residue_class` cover projection of known-empty sets, dimension relations (`equate`, `oppose`, `order_gt`), elimination, delta maps, and residue class detection.

- Parameter and list behavior:
  - `test_align_parameters_1`, `test_align_parameters_2`, and `test_align_parameters` check parameter insertion/alignment on nested tuple spaces and multi-aff construction from unaligned aff lists.
  - `test_drop_unused_parameters` verifies unused parameter dropping for `isl_basic_set`, `isl_set`, and `isl_pw_aff` using plain equality.
  - `test_list` exercises `isl_id_list_alloc/add/insert/drop/get_id/n_id` and relies on identity-preserving `isl_id` references.

- Conversion:
  - `test_ma_conversion`, `set_conversion_tests`, `test_set_conversion`, `conversion_tests`, `test_map_conversion`, `mpa_conversion_tests`, `test_mpa_conversion`, `umap_mupa_conversion_tests`, `test_union_map_mupa_conversion`, and `test_conversion` validate round trips among `isl_multi_aff`, `isl_basic_set`, `isl_set`, `isl_map`, `isl_pw_multi_aff`, `isl_multi_pw_aff`, `isl_union_map`, and `isl_multi_union_pw_aff`.
  - `test_curry` checks that currying produces a non-equal basic map and does not accidentally preserve the original representation.
  - `pullback_tests` and `test_pullback` validate `isl_multi_aff_pullback_multi_aff`, including floor division composition and parameterized/named tuple cases.

- AST and code generation:
  - `test_ast` checks AST expression negation/subtraction printing and expression equality.
  - `test_ast_build` ensures `isl_ast_build_expr_from_set` returns a valid expression even for an empty set.
  - `struct isl_test_codegen_data`, `before_for`, `after_for`, `count_for`, and `select_first` are local callbacks used by AST generation tests.
  - `test_ast_gen1` validates before/after for-loop callbacks, annotations, schedule-space consistency, descendant traversal, and bottom-up AST rewriting.
  - `test_ast_gen2` checks generation with integrally disjoint but rationally overlapping domains and schedule options.
  - `test_ast_gen3` checks unroll minimization through an `at_each_domain` callback count.
  - `test_ast_gen4` toggles `ast_build_exploit_nested_bounds` and verifies whether an outer `if` node is emitted.
  - `create_leaf`, `test_ast_gen5`, and `test_ast_expr` cover recursive leaf generation and guarded min/max expression combination.
  - `test_ast_gen` aggregates the AST generation cases.

- Piecewise affine and multi-affine behavior:
  - `test_pw_multi_aff` validates output-dimension dropping from `isl_pw_multi_aff`.
  - `test_multi_pw_aff_1`, `test_multi_pw_aff_2`, `test_multi_pw_aff_3`, `multi_pw_aff_box_tests`, `test_multi_pw_aff_box`, and `test_multi_pw_aff` cover mixed-domain parsing, explicit-domain dimension involvement, zero-dimensional multi-union-pw-aff construction, and reconstructing box maps from min/max multi-piecewise affine bounds.

- Simplification, lexopt, divs, schedule trees:
  - `test_simplify_1`, `test_simplify_2`, and `test_simplify` are regression tests for simplification of hidden-empty sets and equality elimination.
  - `test_partial_lexmin` protects `isl_basic_map_partial_lexmin` with a GBR context from invalid sample values.
  - `test_compute_divs` checks existential div computation under implicit parameter equalities.
  - `test_schedule_tree`, `test_schedule_tree_prefix`, `test_schedule_tree_group_1`, `test_schedule_tree_group_2`, and `test_schedule_tree_group` validate schedule map extraction, zero-dimensional prefix schedules, grouping, nested grouping, and subtree expansion.

- Duals, tiling, hashes, universe, chambers:
  - `coef_tests`, `sol_tests`, and `test_dual` cover `isl_basic_set_coefficients` and `isl_basic_set_solutions`.
  - `tile_tests` and `test_tile` cover schedule band tiling under `tile_scale_tile_loops` and `tile_shift_point_loops`.
  - `test_domain_hash` compares tuple domain hash to the hash of the domain space.
  - `test_universe` checks universe detection through existentially quantified constraints.
  - `chambers_tests`, `add_cell`, `check_pairwise_disjoint`, and `test_chambers` validate that chambers from `isl_vertices_foreach_disjoint_cell` are pairwise disjoint.

- Executable driver:
  - `tests[]` is the global ordered test registry. It includes many functions defined in earlier chunks plus the functions defined in this chunk.
  - `main` creates default isl options, parses command-line options with `isl_options_parse(..., ISL_ARG_ALL)`, allocates an `isl_ctx`, prints each test name, runs each registered test, frees the context, and returns `0` on success or `-1` on first failure.

## Control Flow

Most functions follow the same pattern: parse isl objects from string literals, apply one or more isl API transformations, compare the result against an expected object or invariant, free all owned isl objects, and return `0`/`isl_stat_ok` on success or `-1`/`isl_stat_error` on failure. Failures are normally reported with `isl_die(ctx, isl_error_unknown, ...)`, after which the function returns an error.

Aggregator functions are shallow and fail fast:

- `test_eval` calls the evaluation subtests sequentially.
- `test_align_parameters`, `test_conversion`, `test_ast_gen`, `test_multi_pw_aff`, `test_simplify`, and `test_schedule_tree_group` call their local subtests and return immediately on the first negative status.
- `test_output`, `test_tile`, `test_dual`, and several conversion tests iterate over static test vector arrays.

The executable-level control flow is centralized in `tests[]` and `main`: `main` iterates through the array in declaration order, prints the human-readable name, and jumps to a shared error path on the first failing function. There is no per-test isolation beyond using one shared `isl_ctx`.

AST generation has callback-driven flow:

- `before_for` runs before each generated loop, increments depth/count state, validates schedule-space consistency by comparing the schedule range with `isl_ast_build_get_schedule_space`, and returns an `isl_id` annotation.
- `after_for` runs after each generated loop, validates callback ordering and annotation depth, and returns the node or a freed error node.
- `count_for` traverses descendants top-down and counts `isl_ast_node_for` nodes.
- `select_first` maps descendants bottom-up and replaces block nodes with their first child.
- `create_leaf` recursively generates an inner AST from the current build schedule and rejects any generated loop.

## State And Mutability

- Test data is mostly immutable static string arrays and anonymous structs: `output_tests`, conversion test arrays, `pullback_tests`, `multi_pw_aff_box_tests`, `coef_tests`, `sol_tests`, `tile_tests`, and `chambers_tests`.
- `struct isl_test_codegen_data` is mutable callback state for AST generation. It tracks `depth`, `before`, and `after` counts and is expected to end with exactly three loop callbacks in `test_ast_gen1`.
- The shared `isl_ctx` carries global option state. This chunk explicitly mutates and restores:
  - `ast_build_exploit_nested_bounds` in `test_ast_gen4`.
  - `ast_build_detect_min_max` in `test_ast_expr`.
  - `tile_scale_tile_loops` and `tile_shift_point_loops` in `test_tile`.
- The test runner uses one `isl_ctx` for all tests. Because option state is shared, tests that mutate options must restore their original values before returning. This chunk does restore those options on the success path, but early failures before restoration would leave the process exiting through `main`'s error path.
- isl objects follow ownership-transfer conventions. Functions frequently pass owned objects into transformation calls and then free the returned object after comparison.

## Dependencies

This chunk depends heavily on the isl C API families for:

- Context/options: `isl_ctx`, `isl_options_*`, `isl_ctx_alloc_with_options`, `isl_ctx_free`.
- Sets/maps/basic objects: `isl_set`, `isl_basic_set`, `isl_map`, `isl_basic_map`, `isl_union_set`, `isl_union_map`.
- Affine objects: `isl_aff`, `isl_pw_aff`, `isl_multi_aff`, `isl_pw_multi_aff`, `isl_multi_pw_aff`, `isl_union_pw_multi_aff`, `isl_multi_union_pw_aff`, `isl_multi_val`.
- Schedule trees and ASTs: `isl_schedule`, `isl_schedule_node`, `isl_ast_build`, `isl_ast_node`, `isl_ast_expr`.
- Vertices/chambers: `isl_vertices`, `isl_cell`.
- Lists/IDs/spaces: `isl_id`, `isl_id_list`, `isl_space`, `isl_basic_set_list`, `isl_union_set_list`.
- Utility macros/types from earlier includes: `ARRAY_SIZE`, `isl_bool`, `isl_stat`, `isl_size`, `isl_int`, `isl_error_unknown`, dimension enums, AST node/op enums, and ownership annotations such as `__isl_give`, `__isl_take`, and `__isl_keep`.

The chunk also depends on helper functions and test functions defined in earlier chunks of the same source file:

- Comparison helpers such as `map_check_equal`, `val_check_equal`, and likely other helpers used by earlier test groups.
- Test functions referenced in `tests[]` but not defined in this chunk, including `test_flow`, `test_val`, `test_fixed`, `test_equal`, `test_disjoint`, `test_product`, `test_dim_max`, `test_aff`, `test_injective`, `test_schedule_whole`, `test_schedule_incremental`, `test_union_map`, `test_union_pw`, `test_locus`, `test_parse`, `test_sv`, `test_recession_cone`, `test_affine_hull`, `test_simple_hull`, `test_coalesce`, `test_factorize`, `test_subset`, `test_subtract`, `test_intersect`, `test_lexmin`, `test_min`, `test_min_mpa`, `test_gist`, `test_pwqp`, `test_lift`, `test_bind`, `test_unbind`, `test_bound`, `test_get_list`, `test_union`, `test_split_periods`, `test_lex`, `test_bijective`, `test_dep`, `test_read`, `test_bounded`, `test_construction`, `test_dim`, `test_application`, `test_convex_hull`, `test_closure`, and `test_isl_bool`.
- The start of `test_eval_aff` and the `aff_eval_tests` array precede this chunk; only the loop tail and cleanup/return are visible here.

## Risks And Edge Cases

- This is a single-process test driver with shared `isl_ctx` option state. If an option-mutating test fails before restoring options, subsequent tests would not run because `main` exits immediately; this is acceptable for this executable but means failure diagnostics can depend on test order.
- Several tests check pointer identity or exact printed strings, not just semantic equality. `test_list` checks that retrieved IDs are the same pointers as originally inserted. `test_output` compares a C-format expression string exactly. These tests can fail on otherwise semantically equivalent implementation changes.
- Many regression inputs use large coefficients, floor divisions, existential variables, and parameterized spaces. They are intentionally sensitive to simplification, integer/rational disjointness, and div normalization behavior.
- Some functions test only "does not crash/fail" semantics, such as `test_partial_lexmin`, `test_compute_divs`, `test_schedule_tree`, and `test_multi_pw_aff_3`, by freeing the result and checking that the pointer was non-null after free. That pattern is valid in this file's style because the pointer value is inspected after free only for nullness, but it is easy to misread as unsafe dereference.
- Callback tests rely on exact AST structure counts. Optimizations in AST generation that change block/loop structure without changing semantics may require updating expected counts.
- `test_tile` restores tiling options only after the loop completes successfully. A failure within the loop exits before restoration, but the process exits immediately afterward.
- `tests[]` has no sentinel; `main` relies on `ARRAY_SIZE(tests)`. Any future manual modification must keep function pointer signatures compatible with `int (*)(isl_ctx *)`.

## Unresolved Cross-Chunk References

- The chunk begins inside a function that was opened earlier. The visible code uses `aff_eval_tests`, `isl_pw_aff_eval`, and `val_check_equal`; the array declaration and function entry are outside this chunk.
- The executable registry at lines 10691-10774 is a whole-file integration point. It references a large number of test functions defined earlier in `isl_test.c`; this chunk cannot verify their local invariants, only that they are registered here.
- Header includes, macro definitions, option argument declarations (`isl_options_args`), ownership annotations, and helper comparison functions are outside the chunk.
- The meaning of individual `tests[]` ordering dependencies is partly cross-chunk. This chunk shows the final order, but any setup assumptions inside earlier test functions are outside this line range.

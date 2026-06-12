# Chunk Research: chunk_d18729db9d21_0001

Source path: `sources/llvm-project/polly/lib/External/isl/isl_test.c`  
Line range: 1-8428

## Scope And Purpose

This chunk contains the opening and main body of `isl_test.c`, a broad C test driver for isl functionality vendored under Polly. It is not library implementation code; it is a dense collection of regression and behavioral tests that exercise parsing, object construction, set/map operations, hulls, coalescing, transitive closure, lexicographic optimization, dependence and flow analysis, schedule construction, affine and piecewise expression algebra, binding/unbinding, product/equality/fixedness, vertices, union operations, loci, and the beginning of evaluation tests.

The file depends on the isl public API plus several private headers, so the tests intentionally inspect internal representation in places, such as `ctx->opt`, `set->n`, `map->n`, and `bset->n_div`. Many tests are built from string descriptions of isl objects and compare the resulting isl objects against expected strings or structural invariants.

Line 8428 is the start of `test_eval_aff`; the function body continues outside this chunk.

## APIs And Test Entry Points

Top-level or externally visible test functions defined in this chunk include:

- `test_parse_map`, `test_parse_map_equal`, `test_parse_pwqp`: simple parse helpers for maps and piecewise quasipolynomials.
- `test_parse`: orchestrates parser tests for maps, affine expressions, multi values, multi piecewise affine expressions, union piecewise multi affine expressions, modulo/floor/min/max syntax, tuple syntax, named parameters, and equivalent textual forms.
- `test_application_case`, `test_application`: read `.omega` test input files and validate applying a basic map to a basic set.
- `test_affine_hull_case`, `test_affine_hull`: validate affine hull behavior from `.polylib` files and targeted div/recession cases.
- `test_coalesce_set`, `test_coalesce_unbounded_wrapping`, `test_coalesce`: validate coalescing semantics and regression cases.
- `test_factorize`: exercises `isl_basic_set_factorizer`.
- `test_one_schedule`, `test_special_schedule`, `test_schedule`, `test_schedule_whole`, `test_schedule_incremental`: validate schedule construction, dependence satisfaction, tilability/parallelism, scheduler options, and algorithm variants.
- `test_plain_injective`, `test_injective`: validate union-map injectivity checks.
- `test_aff`: orchestrates affine, piecewise affine, union piecewise affine, multi piecewise affine, and multi union piecewise affine operations.
- `test_dim_max`, `test_product`, `test_equal`, `test_fixed`, `test_vertices`, `test_union_map`, `test_union_pw`: validate optimization, products, equality/fixedness, vertices, union map/set, and union quasipolynomial operations.

Major static helper/test functions include:

- Parsing/reparse helpers: `test_parse_pwaff`, `test_parse_multi_val`, `test_parse_pma`, `test_parse_upma`, `test_parse_mpa`, `test_parse_mupa`, `test_parse_multi`.
- Generic equality helpers: `val_check_equal`, `map_is_equal`, `map_check_equal`, `set_is_equal`, `set_check_equal`, `uset_is_equal`, `uset_check_equal`.
- Value tests: `test_un_val`, `test_bin_val`, `test_val`.
- Construction and dimension tests: `test_construction_1`, `test_construction_2`, `test_construction`, `test_dim`.
- Integer division/projection tests: `test_elimination`, `test_div`.
- Hull and gist tests: `test_recession_cone`, `test_plain_unshifted_simple_hull_special`, `test_various_simple_hull`, `test_simple_hull`, `test_convex_hull_case`, `test_convex_hull_algo`, `test_convex_hull`, `test_gist_empty_pair`, `test_gist_empty`, `test_plain_gist`, `test_gist`.
- Closure/boolean/lex/min tests: `cocoa_fig_1_right_graph`, `cocoa_fig_1_right_power`, `cocoa_fig_1_right_tc`, `test_closure`, `check_bool`, `test_isl_bool`, `test_lex`, `test_lexmin`, `test_pw_max`, `test_min_special`, `test_min_special2`, `check_single_expr_min`, `test_min_mpa`, `test_min`.
- Dependence/flow tests: `collect_must_may`, `common_space`, `test_dep`, `test_flow`.
- Schedule helpers: `check_injective`, `compute_schedule_with_context`, `compute_schedule`, `test_has_schedule`, `test_padded_schedule`, `test_special_conditional_schedule_constraints`, `test_special_conditional_schedule_constraints_2`, `test_conditional_schedule_constraints`, `test_strongly_satisfying_schedule`, `test_conflicting_context_schedule`, `test_coalescing_schedule`, `test_skewing_schedule`.
- Affine/expression operation suites: `test_upa`, `test_bin_aff`, `test_bin_pw_aff`, `test_upma_test`, `test_bin_upma`, `test_bin_upma_fail`, `test_upma_uset`, `test_un_mpa`, `test_bin_mpa`, `test_un_mupa`, `test_bin_mupa`, `test_mupa_set`, `test_mupa_uset`, `test_mupa_ma`, `test_mupa_pa`, `test_mupa_pma`, `test_mupa_upma`, `test_aff_set_tuple_id`, `test_aff_normalize`.
- Binding/unbinding suites: `test_bind_set`, `test_bind_map_domain`, `test_bind_umap_range`, `test_bind_pma_domain`, `test_bind_pma_domain_wrapped`, `test_bind_aff`, `test_bind_pa`, `test_bind_mupa`, `test_bind`, `test_unbind_set`, `test_unbind_aff`, `test_unbind_multi_aff`, `test_unbind`.
- Locus/evaluation start: `test_locus`, `test_eval_1`, `test_eval_2`, `test_eval_3`, and the declaration/header of `test_eval_aff`.

Several template includes generate additional typed helpers:

- `check_reparse_templ.c`, `check_reparse_test_templ.c`, and `check_parse_fail_test_templ.c` generate parsing/reparse helpers for selected `BASE` types.
- `isl_test_plain_equal_templ.c` generates `*_check_plain_equal` helpers for `multi_val`, `multi_aff`, `aff`, `pw_multi_aff`, `union_pw_aff`, and `union_pw_qpolynomial`.
- `isl_test_list_templ.c` generates list conversion tests for combinations of basic maps, basic sets, sets, maps, union sets, and union maps.

## Control Flow

The chunk is organized as many small test drivers, each returning `0`/`-1` or `isl_stat_ok`/`isl_stat_error`. The common control-flow pattern is:

1. Parse or construct one or more isl objects from string literals, input files, or low-level constructors.
2. Run the isl operation being tested.
3. Compare the output to an expected object, value, boolean, or structural property.
4. Free owned isl objects.
5. Return an error or call `isl_die` on mismatch.

The tests are mostly independent, but larger orchestrators call a sequence of smaller helpers:

- `test_parse` calls multi-expression parsing tests before map and polynomial parsing checks.
- `test_div` includes several hand-built constraint/projection cases, then calls `test_elimination`.
- `test_coalesce` loops over `coalesce_tests`, then calls unbounded-wrapping and special coalescing regressions.
- `test_schedule` is a large scheduler regression suite; it uses `test_one_schedule`, direct scheduler calls, option mutation, special schedule comparison, conditional validity checks, and final targeted regressions.
- `test_aff` is a multiplexer over affine/piecewise/multi-union operation suites before a few direct affine normalization/gist checks.
- `test_bind`, `test_unbind`, `test_locus`, and similar functions aggregate narrow table-driven suites.

Error handling is mixed. Some paths use explicit `if (x < 0) return -1`; others rely on `assert`, especially for historical regression tests where a failed construction or equality indicates an internal failure. Several tests compare against expected output using `isl_die(ctx, isl_error_unknown, ...)` or `isl_die(ctx, isl_error_internal, ...)` before returning failure.

## State And Mutation

Most state is local and owned through isl reference-counted objects, freed in the same function. Important mutable state visible in this chunk includes:

- `srcdir` imported through `isl_srcdir.c`; `get_filename` builds `srcdir/test_inputs/<name>.<suffix>` paths for `.omega` and `.polylib` tests.
- `isl_ctx *ctx` is passed through all tests and supplies allocation, parsing, options, and error reporting.
- Several tests intentionally mutate context options and restore them:
  - `test_convex_hull_algo` temporarily sets `ctx->opt->convex`.
  - `test_coalesce_unbounded_wrapping` uses `isl_options_get/set_coalesce_bounded_wrapping`.
  - `test_schedule` mutates `ctx->opt->schedule_parametric`, `ctx->opt->schedule_outer_coincidence`, and `ctx->opt->schedule_algorithm`; it also uses option accessors for schedule maximize coincidence and coalescing.
  - `test_schedule_whole` and `test_schedule_incremental` temporarily toggle `schedule_whole_component`.
  - `test_bin_upma_fail` temporarily sets `ISL_ON_ERROR_CONTINUE`.
  - `test_coalescing_schedule` temporarily sets `schedule_treat_coalescing`.
- Some tests inspect private object fields:
  - `set->n` in coalescing tests checks single-disjunct results.
  - `map->n` and `map->p[0]` in gist tests inspect disjunct and div counts.
  - `bset->n_div` in integer-division and affine-hull tests checks internal div elimination.

The option mutations are local but risky: early returns before restoration can leak modified scheduler or coalescing settings into later tests. Most code restores after the target call, but not every mutation is protected by a `goto cleanup` style path.

## Dependencies

This chunk includes and depends on:

- C runtime headers: `assert.h`, `stdio.h`, `limits.h`.
- isl private headers: `isl_ctx_private.h`, `isl_map_private.h`, `isl_aff_private.h`, `isl_space_private.h`, `isl_constraint_private.h`, `isl_options_private.h`, `isl_vertices_private.h`, `isl_ast_build_expr.h`.
- isl public headers: `isl/id.h`, `isl/set.h`, `isl/flow.h`, `isl/polynomial.h`, `isl/union_set.h`, `isl/union_map.h`, `isl/schedule.h`, `isl/schedule_node.h`, `isl/ast_build.h`, `isl/val.h`, `isl/ilp.h`, `isl/options.h`.
- Local isl implementation/test helpers: `isl_factorization.h`, `isl_srcdir.c`, `check_reparse_templ.c`, `check_reparse_test_templ.c`, `check_parse_fail_test_templ.c`, `isl_test_plain_equal_templ.c`, `isl_test_list_templ.c`.
- External test data files under `test_inputs` accessed by `get_filename`, including `set.omega`, `application*.omega`, `affine*.polylib`, and `convex*.polylib`.

Core isl API families used in this chunk include set/map parsing, equality/subset/disjoint checks, basic set/map construction, constraints, projection, div computation/removal, hull/gist/coalesce/closure, lexicographic min/max, optimization values, flow/dependence analysis, schedule constraints/schedule tree access, affine/piecewise/multi-union expression algebra, binding/unbinding, vertices, union map/set operations, and polynomial/quasipolynomial evaluation.

## Risks And Edge Cases

- The chunk relies heavily on exact string parsing and exact equality semantics. Changes in isl printer/parser normalization, even semantically equivalent changes, can affect expected comparisons.
- The tests intentionally use private fields and private headers. Internal representation changes in isl can break these tests even when public semantics remain valid.
- Many tests use `assert` rather than structured error returns. In builds with `NDEBUG`, some checks may disappear, changing test coverage and failure behavior.
- Option mutation on `ctx` can contaminate later tests if an error path exits before restoring the original value.
- Some tests read sequentially from input files and assume exact file layout/order. Missing, reordered, or differently normalized test input data will fail the tests.
- There are many table-driven cases with large string literals. These are hard to review mechanically and can hide malformed input or overly strict expectations.
- The tests frequently use private integer-division counts and single-disjunct counts as regressions. These are brittle but intentional, guarding against old crashes, dropped disjuncts, and inaccurate simplifications.
- The scheduler tests validate strong behavioral properties through derived dependence deltas and lexicographic checks, but they can still be sensitive to legal alternative schedules unless the test compares against a specific expected schedule.
- Several functions check for `!object` after freeing the object and rely on the pointer value still being non-null as a proxy for earlier success. This is a common idiom in this file but not a general safe ownership pattern.

## Unresolved Cross-Chunk References

- `test_eval_aff` starts at line 8428 but its implementation is outside this chunk. The `aff_eval_tests` table is fully visible here, but the loop and assertions that consume it are in the next chunk.
- The file-level `main` function and final orchestration of all tests are outside this chunk, so the exact execution order for these functions is unresolved here.
- Later evaluation, output, sample/slice/eliminate/conversion/AST/schedule-tree/domain-hash/universe/chambers tests are declared by `rg` beyond line 8428 but not visible in this chunk.
- Template-generated functions are included here but their source templates are external files; this chunk shows their instantiation points and expected generated helper names, not the template bodies.
- Input fixtures under `test_inputs` are referenced but not included in this chunk; their exact contents are external dependencies.

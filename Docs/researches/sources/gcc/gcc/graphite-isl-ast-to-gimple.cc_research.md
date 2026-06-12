# Research: sources/gcc/gcc/graphite-isl-ast-to-gimple.cc

## Purpose
This file is Graphite's back-end code generator from ISL AST form back into GCC GIMPLE CFG/SSA form. After a SCoP has been detected, translated to polyhedral form, scheduled, and converted into an ISL AST, this module recreates loops, guards, copied basic blocks, scalar repairs, and liveout handling inside a duplicated SESE region.

## Important APIs/Data Structures
- `translate_isl_ast_to_gimple`: central stateful translator that owns the SESE region, codegen error state, merge points for generated `if` regions, and the chosen integer type used for Graphite expressions.
- `ivs_params`: `hash_map<isl_id *, tree>` mapping ISL iterator/parameter identifiers back to GCC trees for IVs and region parameters.
- `ast_build_info`: small annotation attached to generated `for` nodes so `flag_loop_parallelize_all` can mark loops as parallel when dependence tests allow it.
- Expression lowering helpers:
  - `gcc_expression_from_isl_expression`
  - `binary_op_to_tree`
  - `ternary_op_to_tree`
  - `unary_op_to_tree`
  - `nary_op_to_tree`
  - `widest_int_from_isl_expr_int`
- CFG/loop builders:
  - `graphite_create_new_loop`
  - `graphite_create_new_guard`
  - `translate_isl_ast_*`
  - `copy_bb_and_scalar_dependences`
- Entry point: `graphite_regenerate_ast_isl (scop_p)`.

## Control Flow
`graphite_regenerate_ast_isl` is the public driver. It constructs a translator, seeds `ivs_params` from `scop->param_context`, asks `scop_to_isl_ast` to build an ISL AST from `scop->transformed_schedule`, and then wraps the original SESE in a conditional split via `move_sese_in_condition`. Code generation emits into the true branch of that split while the false branch preserves the original code until success is known.

AST construction uses `set_separate_option` to prefer separate loop AST nodes and optionally attaches `ast_build_before_for` so loops can be marked parallel when `carries_deps` says the current schedule prefix carries no dependence. ISL timeouts and errors are converted into missed-optimization diagnostics.

`translate_isl_ast` recursively dispatches on ISL node kinds. `for` nodes are converted by computing lower/upper bounds, guarding empty-trip cases, creating a loop with `create_empty_loop_on_edge`, and then translating the loop body. `if` nodes create an empty guard region and translate both branches. `user` nodes represent original polyhedral basic blocks; they build a mapping from old loop IV positions to newly generated IV trees, then call `copy_bb_and_scalar_dependences` to clone the original block and repair SSA/scalar behavior.

Statement copying is selective. `should_copy_to_new_region` excludes labels, conditions, and most SCEV-analyzable IV definitions. `graphite_copy_stmts_from_block` duplicates non-debug statements, creates fresh SSA defs, rewrites analyzable uses via `get_rename_from_scev`, and inserts any helper statements as early as dominance permits using `gsi_insert_earliest`.

If translation succeeds, `generate_entry_out_of_ssa_copies` and `sese_insert_phis_for_liveouts` reconnect values between original and generated regions. If any codegen error occurred, the generated true branch is deleted and the temporary control-flow wrapper is collapsed back to the original path.

## Dependencies
- ISL AST/schedule APIs for schedule-to-AST conversion, iterator IDs, loop annotations, and AST traversal.
- GCC CFG and loop utilities: `create_empty_loop_on_edge`, `create_empty_if_region_on_edge`, `split_edge`, dominator maintenance, loop deletion.
- GCC SSA/GIMPLE infrastructure: `gimple_copy`, `create_new_def_for`, operand iterators, PHI inspection, `update_stmt`, `fold_stmt_inplace`.
- Scalar evolution and SESE helpers: `cached_scalar_evolution_in_region`, `chrec_apply_map`, `move_sese_in_condition`, `sese_insert_phis_for_liveouts`.
- Diagnostics/dumps via `dump_file`, `dump_printf_loc`, and `timevar`.

## Integration Points
- Consumes `scop->param_context`, `scop->dependence`, and especially `scop->transformed_schedule` prepared by earlier Graphite phases.
- Uses `poly_bb`/`gimple_poly_bb` annotations embedded in ISL user nodes to recover original basic blocks and statement structure.
- Produces transformed GIMPLE directly in the current function CFG, relying on the outer Graphite pass in `graphite.cc` to do deferred SSA repair and CFG cleanup afterward.
- Parallel loop marking feeds later loop-parallelization consumers through `loop->can_be_parallel`.

## Risks
- Codegen is intentionally optimistic: on many failures it emits placeholder values, records `codegen_error`, and later discards the generated region. Any missed cleanup in that rollback path would be fragile.
- Correctness depends on SCEV reconstruction and `iv_map` substitution matching the new loop nest shape. Complex scalar liveouts or unanalyzable expressions are a common failure boundary.
- `gsi_insert_earliest` relies on dominance relationships and non-PHI placement rules; malformed dominance info or unusual debug/use patterns could misplace helper statements.
- The generated loop bounds rely on ISL's atomic upper-bound form; if AST shape assumptions change, `get_upper_bound` becomes invalid.

## Test/Build Signals
- Entire file is gated by `#ifdef HAVE_isl`; without ISL none of this code is built.
- Rich dump hooks exist for schedules, ASTs, copied blocks, and failures, indicating the main validation mode is compiler dump inspection plus Graphite regression tests elsewhere.
- Uses `gcc_assert` heavily around AST shapes, rename maps, and loop structure, so checking builds are expected to catch internal mismatches quickly.
- No selftests live in this file; verification is indirect through Graphite pipeline tests and successful post-pass SSA/loop verification in `graphite.cc`.

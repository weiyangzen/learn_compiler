# Research: sources/gcc/gcc/fortran/frontend-passes.cc

## Purpose

`frontend-passes.cc` implements post-resolution Fortran front-end passes over `gfc_namespace`, `gfc_code`, and `gfc_expr` trees. It combines safety diagnostics, source-tree rewrites, front-end optimizations, MATMUL expansion/BLAS lowering, loop-index interchange, external interface checks, and implicit-pure correction.

The main entry points are `gfc_run_passes`, `gfc_check_externals`, `gfc_fix_implicit_pure`, `gfc_expr_walker`, `gfc_code_walker`, `gfc_dummy_code_callback`, and `gfc_has_dimen_vector_ref`.

## Important APIs and Data Structures

- `gfc_run_passes(gfc_namespace *ns)` orchestrates DO-loop diagnostics, optional consistency checking, front-end optimizations, reduction optimization, optimized-tree dumping, and deferred-character realloc handling.
- `gfc_expr_walker` and `gfc_code_walker` are generic recursive walkers. They invoke caller-provided callbacks and maintain contextual globals for `FORALL`, `DO`, `IF`, `SELECT`, OpenMP workshare/atomic, `WHERE`, array-constructor iterators, and association lists.
- `optimize_namespace` runs the optimization pipeline for one namespace and recursively handles contained namespaces outside explicit `EXEC_BLOCK` bodies.
- `create_var` and `insert_block` synthesize front-end temporary variables and insert an `EXEC_BLOCK` around the current statement when a transformation needs pre-statements.
- `doloop_list` stores active DO-loop metadata as `do_t { gfc_code *c; int branch_level; bool seen_goto; }`.
- `matrix_case` classifies supported MATMUL shapes: `A2B2`, `A2B1`, `A1B2`, transposed variants, and `none`.
- `ind_type` records iterator cost information for loop interchange in `FORALL` and `DO CONCURRENT`.
- Important shared state includes `current_code`, `inserted_block`, `changed_statement`, `current_ns`, `expr_array`, `count_arglist`, `forall_level`, `iterator_level`, `in_where`, `in_assoc_list`, `in_omp_workshare`, `in_omp_atomic`, `doloop_level`, `if_level`, `select_level`, `var_num`, and `n_vars`.

## Control Flow

`gfc_run_passes` first initializes DO-loop tracking and calls `doloop_warn`. In checking builds it also validates statement/expression loci. If errors already exist, it skips optimization. Otherwise it calls `optimize_namespace` when either front-end optimization or loop interchange is enabled. With full front-end optimization it also calls `optimize_reduction`, optionally dumps the optimized parse tree, and releases the common-function-elimination expression vector. If `flag_realloc_lhs` is active, it finishes by calling `realloc_strings`.

`optimize_namespace` sets the active namespace and context flags, then runs a sequence of tree walks:

- `simplify_io_impl_do` rewrites simple implied-DO I/O transfers into array section references.
- `convert_do_while` rewrites nonconstant `DO WHILE` into unconditional `DO` plus leading `IF (.not. cond) EXIT`, preventing later temporary insertion from moving work outside the loop condition.
- `convert_elseif` rewrites `ELSE IF` chains into nested `IF` bodies so block insertion remains structurally correct.
- `cfe_code`/`cfe_expr_0` perform common function elimination by finding duplicate eligible pure or explicitly allowed impure calls, assigning one result to a temporary, and replacing duplicates.
- `optimize_code`/`optimize_expr` perform assignment and expression simplifications such as trimming, lexical comparison lowering, constructor combination, and comparison folding.
- MATMUL processing optionally lifts nested MATMUL calls into temporaries, freezes unsafe arguments, converts rank-2 numeric MATMUL to BLAS calls, or inlines MATMUL as explicit loops.
- `index_interchange` optionally reorders `FORALL`/`DO CONCURRENT` iterators based on array-index access cost.

The MATMUL path is the largest transformation cluster. `matmul_to_var_expr` normalizes MATMUL expressions into assignment shape, `matmul_temp_args` protects dependencies and unsupported argument forms with temporaries, `call_external_blas` builds conditional calls to `sgemm`, `dgemm`, `cgemm`, or `zgemm`, and `inline_matmul_assign` emits explicit initialization and nested DO loops. Runtime checking helpers (`runtime_error_ne`, `matmul_lhs_realloc`, `inline_limit_check`) add bounds checks, allocatable LHS reallocation, and size-limit guards.

The diagnostics path uses `doloop_code` and `do_function` to track active loops, direct control transfers, branches, and procedure calls. It warns or errors when loop index variables are modified through assignments, I/O status/result specifiers, INTENT(OUT/INOUT) procedure arguments, contained procedure bodies, or constant-bound array references that can be proven out of bounds.

The generic walkers are also integration infrastructure. `gfc_code_walker` traverses code-specific payloads, expressions, blocks, I/O specifiers, allocation lists, OpenMP clauses, and nested blocks while restoring contextual state after each statement. `gfc_expr_walker` traverses operator operands, function arguments, constructor elements and iterators, component calls, substring bounds, and array reference bounds.

## Dependencies

This file includes `config.h`, `system.h`, `coretypes.h`, `options.h`, `gfortran.h`, `dependency.h`, `constructor.h`, and `intrinsic.h`.

Major dependencies are the Fortran front-end IR (`gfc_namespace`, `gfc_code`, `gfc_expr`, `gfc_ref`, `gfc_symbol`, `gfc_actual_arglist`, constructors, array specs, loci), diagnostics (`gfc_warning`, `gfc_error_now`, `gfc_internal_error`, option-specific warning IDs), dependency analysis (`gfc_check_dependency`, `gfc_dep_compare_expr`, `gfc_dep_compare_functions`, `gfc_dep_difference`), intrinsic lookup/building (`gfc_intrinsic_function_by_id`, `gfc_build_intrinsic_call`), expression simplification/resolution, GMP/MPFR/MPC arithmetic, OpenMP clause structures, and global option flags such as `flag_frontend_optimize`, `flag_frontend_loop_interchange`, `flag_inline_matmul_limit`, `flag_external_blas`, `flag_external_blas64`, `flag_realloc_lhs`, `flag_allow_argument_mismatch`, and `warn_*` controls.

## Integration Points

- The pass pipeline runs after parsing/resolution and before later lowering, so it mutates the front-end parse tree directly.
- Temporary insertion relies on `EXEC_BLOCK` namespaces, symbol creation, private internal intrinsic names, `attr.fe_temp`, and automatic variables. Later resolution/lowering must accept these synthesized symbols and statements.
- MATMUL lowering integrates with runtime bounds checking, allocation-on-assignment, generated calls to front-end runtime errors, and optional external BLAS ABI expectations.
- External interface checking stores canonical signatures in global-symbol namespaces and compares later calls/interfaces through existing interface comparison code.
- The implicit-pure fixer feeds purity inference by unsetting `implicit_pure` when a procedure body calls a non-pure procedure.
- The walkers are public utilities used by other Fortran front-end code; their traversal coverage and context side effects affect every callback-based pass.

## Risks

- Many transformations depend on global traversal state. Incorrect save/restore of `in_where`, OpenMP flags, loop levels, iterator levels, or association-list state can cause invalid rewrites or missed diagnostics.
- `create_var` inserts blocks and assignments around the current statement. It is deliberately disabled in contexts such as `WHERE`, `FORALL`, iterators, association lists, and OpenMP workshare/atomic because generated statements can be illegal or semantically different there.
- Common function elimination can change side-effect behavior when impure functions are allowed by `-faggressive-function-elimination`; warnings are emitted but wrong-code risk is intentionally user-controlled.
- MATMUL inlining and BLAS lowering are sensitive to rank, shape, transpose/conjugate recognition, alias/dependency checks, vector subscripts, bounds checking, reallocatable LHS handling, and external BLAS integer width.
- DO-loop diagnostics only warn when loop bounds/subscripts are provable enough. Branches, exits, alternate I/O paths, zero-trip loops, and inner loops can suppress or downgrade warnings.
- The generic walkers must keep pace with every `gfc_exec_op`, expression kind, I/O field, and OpenMP clause field. Missing a field means later passes silently ignore part of the tree.
- `convert_to_index_kind` copies an expression but calls `gfc_convert_type_warn` on the original expression when kinds differ, which is a maintenance-sensitive area worth checking carefully if edited.

## Test and Build Signals

Useful signals include successful Fortran front-end bootstrap/build, no `CHECKING_P` location warnings, and passing tests covering:

- `-ffrontend-optimize`, `-fdump-fortran-optimized`, common function elimination, trim/comparison folding, reduction simplification, and array-constructor rewrites.
- `-frealloc-lhs` deferred-character self assignment and MATMUL allocatable LHS cases.
- MATMUL inline and external BLAS modes, including real/complex kind 4/8, transpose/conjugate combinations, bounds checking, vector-subscript rejection, aliasing, and BLAS64 argument width.
- DO-loop index modification diagnostics, INTENT(OUT/INOUT) calls, contained procedures, I/O status targets, and constant-bound subscript warnings.
- `FORALL`/`DO CONCURRENT` loop interchange warnings and behavior.
- External procedure argument mismatch handling, especially `-fallow-argument-mismatch` versus pedantic modes.
- Implicit-pure propagation over contained namespaces.

I did not run a local build or test suite for this research report.

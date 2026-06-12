# Chunk Research: chunk_21a5b85c724e_0001

Source path: `sources/gcc/gcc/omp-expand.cc`
Line range: 1-7720

## Scope and Role

This chunk is the front and largest visible body of GCC's OpenMP/OpenACC expansion pass. It starts with the file prologue and dependencies, defines the `omp_region` tree used to represent lowered OpenMP/OpenACC regions, and implements expansion for parallel/task/teams regions plus most OpenMP loop shapes. The code converts high-level `GIMPLE_OMP_*` markers into explicit CFG, loop structures, calls to libgomp builtins, internal OpenACC builtins, barriers, allocation helpers, and outlined child functions.

The visible range includes combined `parallel for` and `parallel sections` detection, task and taskloop runtime calls, child function outlining, OpenACC collapse helpers, OpenMP collapsed/non-rectangular loop count and iterator setup, ordered doacross source/sink expansion, generic scheduled loops, static scheduled loops with and without chunks, SIMD loop expansion, taskloop outer/inner loop expansion, and only the opening setup of `expand_oacc_for`. The chunk ends mid-function at line 7720, so the full OpenACC partitioned-loop lowering and the dispatcher/final pass entry points are outside this report.

## Visible APIs and Entry Points

- Region tree/state APIs include `struct omp_region`, `root_omp_region`, `omp_any_child_fn_dumped`, `is_combined_parallel`, `is_in_offload_region`, `new_omp_region`, `free_omp_region_1`, `omp_free_regions`, `dump_omp_region`, `debug_omp_region`, and `debug_all_omp_regions`.
- Combined-region analysis and support helpers include `workshare_safe_to_combine_p`, `omp_adjust_chunk_size`, `get_ws_args_for`, and `determine_parallel_type`.
- Runtime-call builders include `expand_parallel_call`, `expand_task_call`, `expand_taskwait_call`, and `expand_teams_call`.
- Outlining and child-function setup is handled by `adjust_context_and_scope`, `vec2chain`, `remove_exit_barrier`, `remove_exit_barriers`, `optimize_omp_library_calls`, and `expand_omp_taskreg`.
- GIMPLE insertion helpers include `gimple_build_cond_empty`, `expand_omp_regimplify_p`, `expand_omp_build_assign`, and `expand_omp_build_cond`.
- OpenACC collapse helpers visible before the incomplete `expand_oacc_for` are `struct oacc_collapse`, `expand_oacc_collapse_init`, and `expand_oacc_collapse_vars`.
- Shared OpenMP loop helpers include `expand_omp_for_init_counts`, `expand_omp_for_init_vars`, `extract_omp_for_update_vars`, `find_lastprivate_looptemp`, `find_phi_with_arg_on_edge`, and `expand_omp_scantemp_alloc`.
- Ordered-loop helpers include `expand_omp_ordered_source`, `expand_omp_ordered_sink`, `expand_omp_ordered_source_sink`, and `expand_omp_for_ordered_loops`.
- Main loop expansion routines in this chunk are `expand_omp_for_generic`, `expand_omp_for_static_nochunk`, `expand_omp_for_static_chunk`, `expand_omp_simd`, `expand_omp_taskloop_for_outer`, `expand_omp_taskloop_for_inner`, and the beginning of `expand_oacc_for`.

## Core State and Data Structures

- `omp_region` is the central state object. It links nested and sibling regions (`outer`, `inner`, `next`), records entry/exit/continue basic blocks, stores the region `gimple_code`, workshare arguments for combined parallel worksharing, schedule kind/modifiers, combined-region flags, lastprivate conditional state, and an ordered statement pointer for ordered depend regions.
- `root_omp_region` owns the top-level region forest. `new_omp_region` inserts regions either under a parent or into this root list, and `omp_free_regions` recursively frees it.
- Loop metadata is not defined here but is consumed heavily through `struct omp_for_data` and `omp_for_data_loop`, filled by `omp_extract_for_data`. This chunk relies on fields such as `collapse`, `ordered`, `non_rect`, `first_nonrect`, `last_nonrect`, `iter_type`, `loop`, `loops`, `chunk_size`, `sched_kind`, `sched_modifiers`, `simd_schedule`, `lastprivate_conditional`, reduction/scan/temp flags, and special triangular-loop state (`first_inner_iterations`, `factor`, `adjn1`).
- Internal lowered clauses are part of the state contract. The code repeatedly searches for `_LOOPTEMP_`, `_REDUCTEMP_`, `_CONDTEMP_`, `_SCANTEMP_`, `_SIMDUID_`, `_SIMT_`, `SCHEDULE`, `ORDERED`, `LINEAR`, `LASTPRIVATE`, `NUM_TASKS`, `GRAINSIZE`, `NOGROUP`, `DEPEND`, `DETACH`, `PROC_BIND`, and other clauses to find compiler-created temporaries and user semantics.
- CFG state is manipulated directly through `basic_block`, `edge`, `gimple_stmt_iterator`, dominators, profile probabilities, loop structures, PHI nodes, and SSA names. Many routines are valid only in non-SSA form, while some include specific SSA repair paths.
- OpenACC collapse state uses `oacc_collapse` per collapsed member, storing base, iteration count, step, tile size, and outer tile iterator.

## Control Flow

- Combined parallel workshare detection starts from the region tree. `determine_parallel_type` checks for a `GIMPLE_OMP_PARALLEL` containing exactly a compatible `GIMPLE_OMP_FOR` or `GIMPLE_OMP_SECTIONS`, verifies perfect CFG nesting, rejects problematic reductions/ordered/static/nonmonotonic cases, and records extra workshare arguments for the eventual combined libgomp call.
- `expand_omp_taskreg` is the main outlining path for `parallel`, `task`, and `teams`. It handles taskwait specially by deleting the `GIMPLE_OMP_TASK` marker and emitting a taskwait-depend call. For normal regions, it either reuses a child function CFG already created by inlining or splits the parent CFG, rewrites the data-argument copy, moves the single-entry/single-exit region into the child function, finalizes child local declarations, updates callgraph edges, performs child cleanup/SSA updates, and dumps the child when requested.
- After outlining, `expand_omp_taskreg` restores lexical/debug scope with `adjust_context_and_scope`, then emits one of `GOMP_parallel*`, `GOMP_task*`, or `GOMP_teams_reg` at the parent call site.
- `expand_parallel_call` selects the exact builtin. Plain parallel uses `GOMP_parallel`; task reductions use `GOMP_parallel_reductions`; combined loops use schedule-specific `GOMP_parallel_loop_*`; combined sections use `GOMP_parallel_sections`. It lowers `if`, `num_threads`, `proc_bind`, workshare bounds/chunk arguments, and reduction return assignment.
- `expand_task_call` builds flags for untied/mergeable/depend/final/priority/detach/taskloop/grainsize/strict/nogroup/reduction, then emits either `GOMP_task` or `GOMP_taskloop{,_ull}` with child/copy/data pointers and loop range temporaries.
- `remove_exit_barrier` walks predecessor returns of a parallel exit and marks nested workshare returns `nowait` when no addressable child locals or enclosing block locals make OpenMP task lifetime unsafe.
- `expand_omp_for_init_counts` computes iteration counts for collapsed and ordered loops. It emits zero-iteration tests, initializes zero-count fallback blocks, multiplies rectangular counts into `fd->loop.n2`, and has special paths for non-rectangular nests. Triangular non-rectangular two-loop cases can use a Faulhaber-style closed form; other cases build explicit counting loops in the CFG.
- `expand_omp_for_init_vars` maps a flattened logical iteration number back to per-loop induction variables. For combined loops, it propagates counts and triangular-loop helper values through `_LOOPTEMP_` clauses. For ordinary loops, it uses division/modulo for rectangular loops, closed-form or fallback search for non-rectangular nests, and emits upper-bound temporaries for bounds that depend on outer induction variables.
- `extract_omp_for_update_vars` builds the continuation/update cascade for collapsed loops, including resetting inner loop variables, recomputing non-rectangular lower/upper bounds, testing loop conditions, and routing control back to the loop body or next outer level.
- Ordered doacross lowering creates and updates iteration counter arrays. Source clauses emit `GOMP_doacross_post` or `_ull_post`; sink clauses conditionally call `GOMP_doacross_wait` or `_ull_wait`, warn for lexically later or impossible dependencies, and split the CFG so waits are skipped when the dependent iteration is outside the iteration space.
- `expand_omp_for_generic` lowers dynamic/guided/runtime/ordered and other runtime-scheduled loops. It emits `GOMP_loop_*_start` or combined-loop `*_next`, initializes per-thread start/end values, handles collapsed and ordered setup, emits sequential loop control, calls `GOMP_loop_*_next`, inserts `GOMP_loop_end{,_nowait,_cancel}`, and repairs PHIs/loop structures in SSA cases.
- `expand_omp_for_static_nochunk` open-codes static scheduling without a chunk. It computes `n`, `q`, `tt`, and each thread/team's `[s0,e0)` range using `omp_get_num_threads/thread_num` or team equivalents, sets up scan/reduction/conditional lastprivate memory when needed, emits the local sequential loop, and replaces the return marker with a barrier or loop-end runtime call.
- `expand_omp_for_static_chunk` open-codes static chunked scheduling. It adds an outer trip loop over chunks assigned round-robin to each thread/team, computes each chunk's `[s0,e0)`, initializes the sequential range, updates trip count in a new block, and includes SSA PHI repair for the redirected chunk loop.
- `expand_omp_simd` lowers non-worksharing SIMD loops. It initializes induction variables, emits vectorizer metadata (`safelen`, `simdlen`, `simduid`, force/dont vectorize), handles `if(false)` and `simdlen(1)`, supports SIMT lane/VF internal functions, creates alternate IVs for non-constant steps, and expands collapsed-loop scalar outer loops around the vectorized innermost loop.
- Taskloop lowering is split: `expand_omp_taskloop_for_outer` computes and stores start/end/count temporaries for the task call and removes the outer loop shell; `expand_omp_taskloop_for_inner` lowers the per-task loop over the assigned range and removes its OpenMP markers.
- `expand_oacc_for` begins OpenACC partitioned-loop lowering. The visible part checks `oacc kernels parallelized` consistency with SSA state, validates `GF_OMP_FOR_KIND_OACC_LOOP`, chooses signed difference and pointer-plus types, records entry/exit/continue blocks, and then stops in a comment at line 7720 before the actual partitioning body.

## Dependencies

- GCC middle-end infrastructure is pervasive: GIMPLE builders/accessors, tree folding/conversion, CFG splitting/edge creation, dominators, loop tree APIs, SSA and PHI utilities, cgraph/varpool finalization, exception cleanup, and dump support.
- OpenMP/OpenACC semantic helpers come from `omp-general.h`, `omp-offload.h`, `gomp-constants.h`, and related lowering code. Key external helpers include `omp_extract_for_data`, `omp_find_clause`, `omp_max_vf`, `omp_build_barrier`, `is_gimple_omp_offloaded`, `gimple_omp_*` accessors, and clause macros.
- Runtime dependencies are represented as GCC builtins and internal functions: `BUILT_IN_GOMP_PARALLEL*`, `BUILT_IN_GOMP_TASK*`, `BUILT_IN_GOMP_LOOP_*`, `BUILT_IN_GOMP_DOACROSS_*`, `BUILT_IN_GOMP_TEAMS_REG`, `BUILT_IN_OMP_GET_*`, `BUILT_IN_MALLOC/FREE/STACK_SAVE/STACK_RESTORE/ALLOCA_WITH_ALIGN`, `IFN_GOMP_MAX_VF`, `IFN_GOMP_SIMT_LANE`, `IFN_GOMP_SIMT_VF`, `IFN_GOACC_TILE`, and `IFN_SQRT`.
- The outlining path depends on `move_sese_region_to_fn`, `DECL_STRUCT_FUNCTION`, `DECL_INITIAL` block layout, local declaration vectors, `cgraph_node::add_new_function`, `cgraph_edge::rebuild_edges`, and current function globals such as `cfun` and `current_function_decl`.
- Offload behavior is inferred by walking enclosing regions with `is_in_offload_region` or checking the current function's `omp declare target` attribute; this changes SIMD chunk adjustment and device-lowering properties.
- Profile and CFG correctness depend on explicit probability assignments and immediate-dominator updates after nearly every split or edge rewrite.

## Risks and Invariants

- Many paths assume precise pre-expansion CFG shapes: region entry blocks with two successors, continue blocks with two successors, branch edges pointing at expected exit/body blocks, and OpenMP markers as the last nondebug statements. The code uses `gcc_assert` extensively and can fail hard if earlier lowering changes these shapes.
- `expand_omp_for_init_counts` asserts non-SSA form for collapsed loop count expansion, but later generic/static paths contain some SSA-specific repairs. Changes around pass placement or SSA state need careful auditing.
- Combined parallel workshare expansion is intentionally conservative. It rejects variable/non-invariant bounds, non-`long` iterator types, non-static restrictions, ordered loops, task reductions, and some conditional lastprivate cases because runtime argument computation can otherwise occur after the parent call site.
- Non-rectangular collapsed loops are high-risk. The code has special closed-form triangular logic, runtime fallback loops, pointer-specific assumptions, signedness restrictions, temporary bounds, and propagation of helper values through `_LOOPTEMP_` clauses. Small expression or type changes can affect both correctness and overflow behavior.
- Ordered doacross lowering is CFG-sensitive and warning-sensitive. It constructs conditional waits manually and contains a FIXME noting that all-zero sink offsets still need a flush-like operation even if the wait could be ignored.
- SIMD/SIMT lowering depends on vectorizer expectations. Alternate IVs are introduced because the vectorizer cannot handle some non-constant-step OpenMP loops directly; regressions here may appear later as missed vectorization rather than immediate wrong code.
- Several routines create stack or heap storage for scan temporaries and conditional lastprivate temporaries. The scan allocation path has explicit FIXME text about future allocator support and must balance malloc/free or stack save/restore paths through split exit blocks.
- Open-coded static schedules duplicate similar arithmetic in no-chunk and chunked variants. They must preserve behavior for pointer iterators, unsigned descending loops, `distribute` team scheduling, combined constructs, `lastprivate(conditional:)`, reductions, scans, and cancellation returns.
- Outlining mutates function ownership and debug context. Incorrect `DECL_CONTEXT`, `BLOCK_VARS`, or local-decls filtering can break debug info, varpool finalization, or child callgraph construction.
- Barrier removal is intentionally limited because OpenMP tasks can outlive a workshare barrier and access addressable locals. The addressability heuristic avoids unsafe removal but may miss optimizations.

## Unresolved Cross-Chunk References

- The chunk ends inside `expand_oacc_for`; all actual OpenACC partitioned-loop CFG generation after the initial validation/type setup is in the next chunk.
- The dispatcher that chooses among `expand_omp_for_generic`, static variants, SIMD, taskloop, and OpenACC is declared later as `expand_omp_for` and is outside this visible range.
- The top-level expansion recursion `expand_omp`, region discovery (`build_omp_regions_*`), pass classes, and `omp_make_gimple_edges` are outside this chunk even though helpers here are designed for them.
- `omp_extract_for_data`, OpenMP lowering that creates `_LOOPTEMP_`/`_REDUCTEMP_`/`_CONDTEMP_` clauses, and the exact shape of `omp_for_data` are defined elsewhere; this chunk only consumes their contract.
- Runtime builtins and internal functions are referenced by enum value and call construction only; their declarations/lowering and libgomp implementations are outside this file.
- Some child-function and CFG helpers such as `move_sese_region_to_fn`, `omp_build_barrier`, `gimple_purge_dead_eh_edges`, and lower-level loop/dominator verification are external GCC infrastructure.
- Ordered region collection relies on `region->inner` entries of type `GIMPLE_OMP_ORDERED` with `ord_stmt` already set; the construction of those region fields appears in later region-building code, not in this chunk.

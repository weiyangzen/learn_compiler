# Research: sources/gcc/gcc/omp-expand.cc

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_21a5b85c724e_0001: lines 1-7720
- chunk_f2ce873f3c62_0002: lines 7721-11218

## Synthesized Findings

### chunk_21a5b85c724e_0001 lines 1-7720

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


### chunk_f2ce873f3c62_0002 lines 7721-11218

# Chunk Research: chunk_f2ce873f3c62_0002

Source path: `sources/gcc/gcc/omp-expand.cc`
Line range: 7721-11218

## Scope

This chunk covers the latter part of OpenACC loop expansion, the main OpenMP loop dispatcher, expansion for sections/single/synchronization constructs, OpenMP atomic lowering, OpenMP/OpenACC target outlining and launch-call generation, recursive region expansion, OMP region-tree construction, pass entry points, and temporary CFG edge construction for OMP GIMPLE statements.

The chunk begins inside `expand_oacc_for`, whose declaration and initial setup are just before the requested range. It ends at the end of `omp_make_gimple_edges`.

## APIs and Entry Points

### `expand_oacc_for` tail, lines 7721-8187

Expands an OpenACC partitioned loop into normal CFG plus `IFN_GOACC_LOOP` internal-function calls. The visible part:

- Validates expected entry/continue block shapes.
- Creates loop control temporaries such as `.step`, `.offset`, `.bound`, `.chunk_no`, `.chunk_max`, and tiling temporaries.
- Emits `IFN_GOACC_LOOP_CHUNKS`, `IFN_GOACC_LOOP_STEP`, `IFN_GOACC_LOOP_OFFSET`, and `IFN_GOACC_LOOP_BOUND`.
- Replaces `GIMPLE_OMP_FOR`, `GIMPLE_OMP_CONTINUE`, and `GIMPLE_OMP_RETURN`.
- Handles collapsed and tiled OpenACC loops through `expand_oacc_collapse_init` and `expand_oacc_collapse_vars`.
- Rebuilds CFG edges and loop metadata for chunk, body, and optional tiled element loops.

### `expand_omp_for`, lines 8190-8367

Main dispatcher for `GIMPLE_OMP_FOR` regions. It extracts `omp_for_data`, validates some non-rectangular loops, normalizes abnormal edge flags, and dispatches to:

- `expand_omp_simd` for SIMD.
- `expand_oacc_for` for OpenACC loop.
- `expand_omp_taskloop_for_inner` / `expand_omp_taskloop_for_outer`.
- `expand_omp_for_static_nochunk` / `expand_omp_for_static_chunk`.
- `expand_omp_for_generic` for dynamic/guided/runtime/ordered or reduction-temp cases.

For generic loops it selects libgomp start/next builtins from schedule kind, ordered status, monotonic/nonmonotonic modifiers, conditional lastprivate, and unsigned long long iteration type.

### `expand_omp_sections`, lines 8395-8655

Expands `GIMPLE_OMP_SECTIONS` regions into:

- A start/next runtime call, using `GOMP_sections_start`, `GOMP_sections_next`, or `GOMP_sections2_start` when reduction or conditional lastprivate temporaries are present.
- A switch over the section selector, with case 0 going to the exit/reduction block and one case for each `GIMPLE_OMP_SECTION`.
- A default block containing `BUILT_IN_TRAP`.
- A continuation block that calls `GOMP_sections_next`.
- A final `GOMP_sections_end`, `GOMP_sections_end_nowait`, or `GOMP_sections_end_cancel`.

### `expand_omp_single`, lines 8659-8690

Removes `GIMPLE_OMP_SINGLE` or `GIMPLE_OMP_SCOPE` entry markers and, when needed, replaces the exit `GIMPLE_OMP_RETURN` with an OpenMP barrier built by `omp_build_barrier`.

### `expand_omp_synch`, lines 8694-8728

Generic marker removal for synchronization-like constructs: single, master, masked, taskgroup, ordered, critical, and teams. Host `GIMPLE_OMP_TEAMS` is special-cased into `expand_omp_taskreg`.

### Memory-order helpers, lines 8731-8782

`omp_memory_order_to_fail_memmodel` and `omp_memory_order_to_memmodel` translate OpenMP atomic memory-order encodings into GCC `memmodel` values. The fail-order helper respects explicit fail clauses; the main helper returns the stronger of success/fail when needed to preserve warning behavior around invalid compare-exchange failure models.

### Atomic expansion helpers, lines 8786-9679

The atomic lowering API consists of:

- `expand_omp_atomic_load`: lowers atomic read to `__atomic_load_n`.
- `expand_omp_atomic_store`: lowers atomic write or exchange to `__atomic_store_n` / `__atomic_exchange_n`.
- `expand_omp_atomic_fetch_op`: recognizes simple `tmp OP rhs` update patterns and lowers to fetch-op or op-fetch builtins.
- `expand_omp_atomic_cas`: recognizes compare-exchange idioms and emits `IFN_ATOMIC_COMPARE_EXCHANGE`.
- `expand_omp_atomic_pipeline`: emits a compare-exchange retry loop.
- `expand_omp_atomic_mutex`: fallback using `GOMP_atomic_start` / `GOMP_atomic_end`.
- `expand_omp_atomic`: orchestrates the priority order above after checking size, mode, alignment, and target capabilities.

### OpenACC kernels loop marking, lines 9685-9721

`mark_loops_in_oacc_kernels_region` marks a single perfectly nested outer-loop chain inside an OpenACC kernels region by setting `loop->in_oacc_kernels_region`. Regions with zero/multiple outer loops or sibling inner loops are left unmarked.

### Target argument helpers, lines 9727-9833

Helpers encode target launch metadata:

- `get_target_argument_identifier_1` combines device, subsequent-param marker, and argument id.
- `get_target_argument_identifier` converts that identifier to pointer type.
- `get_target_argument_value` embeds a small integer value into the encoded pointer argument.
- `push_target_argument_according_to_value` uses embedded form for signed 15-bit immediates, otherwise emits identifier plus value.
- `get_target_arguments` creates a null-terminated local pointer array for `GOMP_target`, currently carrying `num_teams` and `thread_limit`.

### `expand_omp_target`, lines 9838-10659

Expands `GIMPLE_OMP_TARGET` into outlined child functions and runtime launch/data calls. It supports OpenMP target/data/update/enter/exit and OpenACC parallel/kernels/serial/data/update/declare variants.

Major responsibilities:

- Validate target kind.
- Identify offloaded target regions and child functions.
- Attach OpenACC attributes to child functions.
- Move offloaded region CFG into the child function with `move_sese_region_to_fn`.
- Finalize child local variables and cgraph state.
- Add offload table entries when enabled.
- Build a special no-host child for `ancestor:1` targets.
- Choose the runtime builtin (`GOMP_target*`, `GOACC_parallel`, `GOACC_data_start`, etc.).
- Handle OpenMP `device`, `nowait`, `depend`, and `if` clauses.
- Handle OpenACC `if`, `self`, `async`, and `wait` clauses through GOACC flag/tag arguments.
- Marshal target data vectors into runtime call arguments.
- Emit the final builtin call and remove the original `GIMPLE_OMP_TARGET` marker for non-offloaded standalone forms.

### Recursive expansion and region building, lines 10668-10945

`expand_omp` walks an `omp_region` tree depth-first, expanding inner regions before outer regions. It dispatches by region type to the expanders above and to earlier-file helpers.

`build_omp_regions_1` scans the dominator tree, builds nested `omp_region` nodes from terminal OMP GIMPLE markers, and records exits/continues. Standalone-like target/update/data, ordered depend, taskwait depend, and taskgroup markers are treated so they do not become enclosing parents.

`build_omp_regions_root`, `omp_expand_local`, `build_omp_regions`, and `execute_expand_omp` are local/root variants and pass-level entry points. `execute_expand_omp` builds the region forest, removes exit barriers, expands regions, frees the region tree, and returns cleanup/update TODO flags.

### Pass objects, lines 10954-11044

Defines:

- `pass_expand_omp` / `make_pass_expand_omp`, pass name `ompexp`, running before SSA creation when OpenMP/OpenACC flags are enabled and no errors were seen.
- `pass_expand_omp_ssa` / `make_pass_expand_omp_ssa`, pass name `ompexpssa`, requiring CFG and SSA and gated on missing `PROP_gimple_eomp`.

### `omp_make_gimple_edges`, lines 11051-11218

Called from `tree-cfg.cc::make_edges` to create provisional CFG edges for OMP GIMPLE markers. It creates `omp_region` nesting while adding fallthrough, abnormal, loopback, section switch, and task skip edges according to construct type.

## Control Flow

OpenACC loop expansion rewrites a structured `GIMPLE_OMP_FOR` region into one or more explicit loops:

1. Split the original entry block to create `head_bb`.
2. Emit chunk/range/step setup before the old `GIMPLE_OMP_FOR` and remove the marker.
3. In `head_bb`, compute offset and bound through `IFN_GOACC_LOOP` calls and branch on `offset LTGT bound`.
4. In body, assign the user loop variable and collapsed/tiled induction variables.
5. In continue, increment offset, test against bound, and remove `GIMPLE_OMP_CONTINUE`.
6. If chunking is enabled, split the exit into `bottom_bb` and loop back to `head_bb` while `chunk_no < chunk_max`.
7. Remove `GIMPLE_OMP_RETURN` and synthesize final live value for the loop induction variable.
8. Allocate loop-tree nodes for chunk/body/inner tiled loops.

`expand_omp_for` is dispatch-oriented. It chooses specialized expansion paths before falling back to the generic runtime-loop path. The generic path computes `fn_index`, schedule argument bits, start builtin, and next builtin, then delegates to `expand_omp_for_generic`.

`expand_omp_sections` rewires a multi-successor sections switch:

1. Entry computes a section number.
2. `GIMPLE_OMP_SECTIONS_SWITCH` becomes a `switch`.
3. Each section marker becomes a case label and its marker/return is removed.
4. The continuation block calls `GOMP_sections_next` and falls back to the switch.
5. The exit block calls the matching sections-end runtime function.

Atomic expansion is a cascade:

1. Reject unsupported sizes/modes/alignments.
2. Try direct load/store/exchange forms for simple atomic read/write.
3. Try specialized fetch-op if the store block has exactly the expected assignment plus atomic store.
4. Try compare-exchange idiom recognition in non-SSA.
5. Try a compare-exchange loop.
6. Use mutex fallback.

Target expansion has two control-flow phases:

- For offloaded structured regions, it physically splits/removes the target marker, converts the exit marker to `return`, and moves the single-entry/single-exit region into the child function.
- In the parent, it may add small conditional CFG diamonds for `if`, `self`, and dynamic device adjustment before emitting the runtime launch/data call.

`expand_omp` itself is a depth-first recursive dispatcher. It records combined parallel/workshare state before expanding children, saves/restores `input_location`, and resets dumping state after child-function dumps.

`build_omp_regions_1` uses dominator-tree recursion rather than linear CFG order. It changes the current parent on entry markers, rolls back on return/atomic-store markers, and records continue blocks without creating new regions.

`omp_make_gimple_edges` performs earlier provisional CFG construction. Notable synthetic edges include abnormal loopback and zero-iteration edges for `GIMPLE_OMP_FOR`, section switch-to-section edges, section exit-to-continue edges, task non-scheduling abnormal edge, and target-region parent nesting decisions.

## State and Data Mutations

Important state mutated in this chunk:

- CFG edges and flags: frequent calls to `split_block`, `make_edge`, `remove_edge`, `single_succ_edge`, `BRANCH_EDGE`, `FALLTHRU_EDGE`, and direct `edge->flags` updates.
- Loop metadata: `alloc_loop`, `add_loop`, `loops_state_set (LOOPS_NEED_FIXUP)`, `loop->in_oacc_kernels_region`, and child function loop-state propagation.
- GIMPLE statement streams: marker statements are removed with `gsi_remove`; replacement calls/assignments/conditions are inserted with `gsi_insert_before`, `gsi_insert_after`, and `gsi_replace`.
- SSA state: atomic and OpenACC paths create SSA names, phi nodes, and release definitions when removing statements in SSA form.
- Region tree globals: `root_omp_region` is built/freed outside this chunk but used by build/execute helpers here; `omp_any_child_fn_dumped` tracks child dump emission.
- Function/cgraph state: `expand_omp_target` updates child function bodies, blocks, local decls, cgraph nodes, offload tables, attributes, assembler names, and EH cleanup.
- Runtime-call argument vectors: `auto_vec<tree>` arguments are assembled for target and OpenACC launch calls.
- OpenACC child attributes: child functions get attributes such as `oacc parallel`, `oacc kernels`, `oacc serial`, `oacc parallel_kernels_parallelized`, or `oacc parallel_kernels_gang_single`.

## Dependencies

This chunk depends heavily on GCC middle-end infrastructure:

- GIMPLE APIs: `gimple_build_call`, `gimple_build_call_internal`, `gimple_build_assign`, `gimple_build_cond_empty`, `gimple_build_switch`, `gimple_build_return`, marker accessors, and statement iterators.
- Tree construction/folding APIs: `build_int_cst`, `fold_build*`, `fold_convert`, `build_fold_addr_expr`, `build_simple_mem_ref`, `build_case_label`, `build4`.
- CFG and dominance APIs: `split_block`, `make_edge`, `single_succ`, edge macros, `dominated_by_p`, dominator setters, and loop tree APIs.
- OpenMP/OpenACC clause and region helpers: `omp_extract_for_data`, `omp_find_clause`, `is_combined_parallel`, `is_gimple_omp_oacc`, `is_gimple_omp_offloaded`, `remove_exit_barriers`, `omp_free_regions`.
- Runtime builtin declarations: `BUILT_IN_GOMP_LOOP_*`, `BUILT_IN_GOMP_SECTIONS_*`, `BUILT_IN_GOMP_TARGET*`, `BUILT_IN_GOACC_*`, atomic builtins, and trap/barrier helpers.
- Target capability queries: `can_atomic_exchange_p`, `can_compare_and_swap_p`, `can_atomic_load_p`.
- Offloading/cgraph helpers: `move_sese_region_to_fn`, `adjust_context_and_scope`, `cgraph_node`, `varpool_node`, `offload_funcs`, `gimplify_function_tree`.

## Risks and Edge Cases

- The chunk starts after `expand_oacc_for` setup, so invariants around `fd`, `diff_type`, `gwv`, `chunk_size`, `iter_type`, and block variables are inherited from prior lines.
- OpenACC tiling is constrained to non-SSA upward loops. The code asserts `!gimple_in_ssa_p (cfun) && up` for collapse/tiling paths.
- OpenACC chunking is disabled in SSA kernels-parallelized mode, while non-SSA mode creates an explicit chunk loop. Mixing assumptions would break edge/loop construction.
- Several paths manually toggle edge flags with XOR, which assumes the incoming edge shape exactly matches the asserted lowering pattern.
- `expand_omp_for` non-rectangular step validation only diagnoses constant combinations visible in the extracted loop data.
- `expand_omp_sections` assumes the section switch successor set still matches the region tree, with special handling for reduction-generated extra blocks.
- `expand_omp_atomic_fetch_op` has an explicit `FIXME`: it only recognizes a rigid two-statement store-block pattern and does not perform data-flow search.
- `expand_omp_atomic_cas` is only attempted outside SSA form and only recognizes particular conditional-expression shapes.
- Atomic fallback to `GOMP_atomic_start/end` is spec-dependent and not globally atomic for non-OMP accesses, as the in-code comment notes.
- `expand_omp_target` is sensitive to child function CFG absence, local declaration ownership, cgraph rebuilding, LTO/offload flags, and EH edge cleanup.
- Dynamic device adjustment mutates the `device` temporary in a new conditional CFG diamond; incorrect dominance or iterator placement would affect launch-call operands.
- `build_omp_regions_1` depends on dominator-tree shape and terminal OMP markers. Malformed marker placement is generally asserted rather than recovered.
- `omp_make_gimple_edges` creates abnormal edges for loop markers to prevent later splitting; later expansion code must clear or replace these flags where appropriate.

## Unresolved Cross-Chunk References

Visible calls and state whose definitions are outside this requested range:

- Earlier OMP expansion helpers: `expand_omp_taskreg`, `determine_parallel_type`, `expand_omp_simd`, `expand_omp_taskloop_for_outer`, `expand_omp_taskloop_for_inner`, `expand_omp_for_static_nochunk`, `expand_omp_for_static_chunk`, `expand_omp_for_generic`, and ordered-loop helpers.
- OpenACC collapse/launch helpers: `expand_oacc_collapse_init`, `expand_oacc_collapse_vars`, `oacc_set_fn_attrib`, `oacc_replace_fn_attrib`, and `oacc_launch_pack`.
- Region infrastructure: `new_omp_region`, `dump_omp_region`, `remove_exit_barriers`, `omp_free_regions`, and the `omp_region` structure fields.
- Barrier/assignment utilities: `omp_build_barrier`, `expand_omp_build_assign`, `expand_omp_build_cond`.
- Offload outlining utilities: `move_sese_region_to_fn`, `adjust_context_and_scope`, `clone_function_name`, and offload table management.
- External consumer: `omp_make_gimple_edges` is documented as called from `tree-cfg.cc::make_edges`; this chunk does not show that caller.

## Summary

This chunk is the back half of GCC's OMP expansion pass implementation. It turns high-level OMP/OpenACC GIMPLE markers into explicit CFG, loop metadata, target child functions, and libgomp/GOACC/atomic runtime calls. The highest-risk areas are manual CFG surgery, SSA/non-SSA split behavior, atomic pattern recognition, and target offload outlining because they coordinate many GCC subsystems at once.


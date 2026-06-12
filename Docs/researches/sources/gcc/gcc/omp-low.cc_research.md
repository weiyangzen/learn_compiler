# Research: sources/gcc/gcc/omp-low.cc

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_528464c20302_0001: lines 1-8342
- chunk_fe081d48135f_0002: lines 8343-15758

## Synthesized Findings

### chunk_528464c20302_0001 lines 1-8342

# Chunk Research: chunk_528464c20302_0001

Source path: `sources/gcc/gcc/omp-low.cc`
Line range: 1-8342

## Scope

This chunk starts GCC's OpenMP/OpenACC lowering implementation. It covers the core `omp_context` model, the scanning pass that discovers and validates OpenMP/OpenACC GIMPLE regions, setup of child functions and data marshalling records, early clause remapping, and the first receiver/sender lowering helpers through the beginning of OpenACC loop head marker emission. The chunk ends inside `lower_oacc_head_mark`; that function is incomplete in this range.

## Primary APIs and Entry Points

- `struct omp_context`: central per-construct state. It embeds `copy_body_data`, links to `outer`, stores the owning `stmt`, declaration maps, receiver/sender record types, task firstprivate records, block vars, cancellation labels, SIMD/SIMT and scan flags, task reduction metadata, lastprivate conditional maps, allocate maps, OpenACC reduction clause chains, nesting flags, and OpenACC privatization candidates.
- Context creation/lookup/destruction: `new_omp_context`, `maybe_lookup_ctx`, `delete_omp_context`, `lookup_decl`, `maybe_lookup_decl`, `lookup_decl_in_outer_ctx`, `maybe_lookup_decl_in_outer_ctx`.
- Scanner entry: `scan_omp`, with callbacks `scan_omp_1_stmt` and `scan_omp_1_op`.
- Construct scanners: `scan_omp_parallel`, `scan_omp_task`, `scan_omp_for`, `scan_omp_simd`, `scan_omp_simd_scan`, `scan_omp_sections`, `scan_omp_single`, `scan_omp_target`, `scan_omp_teams`.
- Clause scanning/remapping: `scan_sharing_clauses`, `install_var_field`, `install_var_local`, `fixup_remapped_decl`, `fixup_child_record_type`, `finish_taskreg_scan`.
- Child function setup: `create_omp_child_function_name`, `create_omp_child_function`, `finalize_task_copyfn`.
- Receiver/sender reference construction: `build_receiver_ref`, `build_sender_ref`, `build_outer_var_ref`, `use_pointer_for_field`.
- Lowering helpers introduced in this chunk: `omp_reduction_init_op`, `omp_reduction_init`, `omp_clause_aligned_alignment`, `lower_rec_simd_input_clauses`, `lower_private_allocate`, `lower_rec_input_clauses`, `lower_lastprivate_conditional_clauses`, `lower_lastprivate_clauses`, `lower_oacc_reductions`, `lower_reduction_clauses`, `lower_copyprivate_clauses`, `lower_send_clauses`, `lower_send_shared_vars`, and partial `lower_oacc_head_mark`.

Publicly visible non-static functions in this range include `omp_member_access_dummy_var`, `omp_find_combined_for`, `omp_reduction_init_op`, and `omp_reduction_init`.

## Control Flow

The scanner phase creates an `omp_context` tree mirroring nested OpenMP/OpenACC constructs. `scan_omp` walks a `gimple_seq`; `scan_omp_1_stmt` validates nesting first, then dispatches to construct-specific scanners. Those scanners create contexts, initialize marshalling records where needed, scan data-sharing clauses, recurse into bodies and loop operands, and sometimes rewrite statements in place. Empty `parallel`/`task` bodies may be replaced with nops. SIMD may be duplicated into SIMT and fallback SIMD paths, and `inscan` SIMD reductions are split into input and scan phase loops.

`scan_sharing_clauses` is the main clause classifier. It handles private/shared/firstprivate/lastprivate/linear/reduction/in_reduction/task_reduction/copyin/copyprivate/map/device pointer/allocate/OpenACC loop clauses. It installs local remaps, receiver/sender record fields, task firstprivate fields, and target-map fields. It also records OpenACC reduction clauses for consistency checks, strips unsupported OpenACC kernels reductions, validates dynamic allocator requirements in offload contexts, and scans embedded reduction/lastprivate/linear GIMPLE sequences when needed.

`check_omp_nesting_restrictions` is called before scanning each OpenMP/OpenACC statement. It rejects or warns on invalid nesting: non-OpenACC inside OpenACC regions, target regions with `device(ancestor)`, invalid constructs inside `simd`, invalid constructs in `teams`, work-sharing nesting violations, bad `cancel`/`cancellation point` placement, invalid `ordered`/`doacross` forms, same-name nested critical regions, target/OpenACC/OpenMP mismatches, and nested offload limitations. When validation fails, `scan_omp_1_stmt` replaces the offending statement with a nop.

After scan, `finish_taskreg_scan` lays out task/parallel/teams records. It revisits fields if `make_addressable_vars` changed pointer-vs-copy decisions, moves special `_reductemp_`, `_looptemp_`, detach, and VLA fields into ABI-required positions, lays out record types, fixes receiver pointer types, and sets task argument size/alignment.

The lowering helpers in the latter part emit GIMPLE for receiver-side initialization and cleanup. `lower_rec_input_clauses` performs multiple passes: fixed-size privates first, variable-size privates second, then optional task-reduction remapping and handling. It initializes private/firstprivate/copyin/reduction variables, handles array-section reductions, UDR reduction init/merge sequences, taskgroup reduction buffers, OpenMP allocator-backed privates, SIMD/SIMT lane privatization, copyin barriers, and `safelen` adjustment. `lower_lastprivate_clauses` copies lastprivate/linear values back, including conditional lastprivate and SIMD/SIMT last-lane handling. `lower_reduction_clauses` emits atomic update for a single simple OpenMP reduction or wraps multiple/complex reductions in `GOMP_atomic_start/end`.

## State and Data Structures

- `all_contexts`: global splay tree mapping `gimple *stmt` to `omp_context *`.
- `taskreg_nesting_level` and `target_nesting_level`: pass-global nesting counters. This chunk actively uses `taskreg_nesting_level`; `target_nesting_level` is declared here and likely used later.
- `make_addressable_vars`: bitmap of decls forced addressable during scanning, used to keep marshalling decisions consistent.
- `global_nonaddressable_vars`: bitmap preserving initially non-addressable globals across the pass.
- `taskreg_contexts`: vector of task/parallel/host teams contexts collected for later finishing.
- `task_cpyfns`: vector for task copy functions; declared here and used outside this chunk.
- Per-context maps: `ctx->cb.decl_map` remaps source declarations; `field_map` maps variables or special keys to receiver record fields; `sfield_map` maps task firstprivate sender fields; `lastprivate_conditional_map`, `allocate_map`, and `task_reduction_map` handle specialized clause state.
- Record state: `record_type`, `srecord_type`, `sender_decl`, and `receiver_decl` form the ABI-visible marshalling structures between parent and child/task/offload functions.

The code uses stable but overloaded splay-tree keys: direct `tree` variables, addresses of `DECL_UID`, addresses of `DECL_NAME`, `DECL_CONTEXT` addresses for target reductions, and whole map clauses for target map/attach cases. These key conventions are local contracts between scan and lower functions.

## Dependencies

This chunk depends heavily on GCC tree/GIMPLE infrastructure and OpenMP helpers:

- Tree and GIMPLE construction/remapping: `copy_body_data`, `remap_decl`, `remap_type`, `copy_tree_body_r`, `walk_tree`, `walk_gimple_seq_mod`, `gimplify_*`, `gimple_build_*`, `build_*`, `fold_*`, `insert_decl_map`, `record_vars`.
- OpenMP/OpenACC helpers from included headers: `omp_extract_for_data`, `omp_find_clause`, `omp_build_component_ref`, `omp_build_barrier`, `omp_privatize_by_reference`, `omp_is_allocatable_or_ptr`, `omp_runtime_api_call`, `omp_max_vf`, `omp_max_simt_vf`, `is_gimple_omp_oacc`, `is_gimple_omp_offloaded`, and libgomp/GOACC constants.
- Language hooks: `lang_hooks.decls.omp_*` for member dummy recognition, array descriptors, private outer refs, constructors, destructors, assignment ops, deep mapping, and default/copy constructors.
- Target hooks: `targetm.vectorize.*` for default aligned clause assumptions.
- Callgraph/offload machinery: `cgraph_node`, `varpool_node`, `oacc_get_fn_attrib`, function attributes such as `omp target entrypoint`, `omp declare target`, and `noclone`.
- Runtime/internal functions and builtins: `BUILT_IN_GOMP_ALLOC`, `BUILT_IN_GOMP_FREE`, `BUILT_IN_GOMP_TASK_REDUCTION_REMAP`, `BUILT_IN_GOMP_ATOMIC_START/END`, `BUILT_IN_OMP_GET_THREAD_NUM`, `IFN_GOMP_SIMT_*`, `IFN_GOMP_SIMD_*`, `IFN_GOACC_REDUCTION`, and partial `IFN_UNIQUE_OACC_HEAD_MARK`.

## Risks and Edge Cases

- Field keying is subtle. `install_var_field` can key by variable, clause tree, `DECL_UID`, `DECL_NAME`, or explicit key expression. A mismatch between scan-time key and lower-time lookup would produce wrong marshalling or assertions.
- `use_pointer_for_field` depends on addressability, global visibility, nested contexts, task deferral, readonly/reference semantics, and OpenACC exclusions. Later addressability changes are patched by `finish_taskreg_scan`, but this remains a high-risk decision point.
- `DECL_ABSTRACT_ORIGIN` is temporarily repurposed to remember the variable behind record fields. `delete_omp_context` and select lowering paths clear it to avoid corrupt debug info; missing a path can leak bogus debug metadata.
- Variable-sized declarations rely on `DECL_VALUE_EXPR`, remapped sizes, alloca/allocation sequencing, and scanning fixed-size clauses before variable-size clauses. Ordering bugs can surface as invalid GIMPLE or wrong allocation size.
- OpenACC kernels handling is intentionally partial: reductions in kernels are checked and then stripped, and kernels decomposed parts have special assertions.
- SIMD/SIMT handling has many opt-out paths: variable-size types, array linear clauses, UDR reductions, boolean reductions on non-integral types, nonconstant `if`, `simdlen(1)`, and conditional lastprivate can force `max_vf` or disable SIMT. These restrictions affect vectorization and correctness.
- Task reductions use multi-pass counting and buffer remapping; off-by-one errors in `task_reduction_cnt`, `task_reduction_cntorig`, and offset reads from `_REDUCTEMP_` would corrupt task reduction state.
- `check_omp_nesting_restrictions` both reports diagnostics and mutates parent target context flags (`teams_nested_p`, `nonteams_nested_p`) and cancellation flags. Diagnostic-only-looking changes can affect later transformations.
- `lower_reduction_clauses` uses relaxed `OMP_ATOMIC` only for exactly one simple reduction; complex reductions use `GOMP_atomic_start/end`, which has broader synchronization cost.
- The chunk ends mid-function in `lower_oacc_head_mark`, so OpenACC partition marker behavior cannot be fully assessed here.

## Unresolved Cross-Chunk References

- `lower_omp` is only forward-declared and called from many helper paths. The main lowering dispatcher and its sequencing are outside this chunk.
- `maybe_catch_exception` is forward-declared and used by `finalize_task_copyfn`, but its implementation is outside this range.
- `omp_find_scan` is forward-declared and used by `scan_omp_simd_scan`; its implementation is outside this range.
- `target_nesting_level`, `task_cpyfns`, `cancel_label`, `oacc_privatization_candidates`, and several context flags are initialized or declared here but are completed or consumed later.
- `lower_oacc_head_mark` begins at line 8316 and continues past line 8342; its switch over `GANG`, `WORKER`, `VECTOR`, and marker emission is incomplete in this chunk.
- Sender/receiver lowering here depends on later routines that call `lower_rec_input_clauses`, `lower_send_clauses`, `lower_send_shared_vars`, and related cleanup in the correct order.


### chunk_fe081d48135f_0002 lines 8343-15758

# Chunk Research: chunk_fe081d48135f_0002

Source path: `sources/gcc/gcc/omp-low.cc`
Line range: 8343-15758

## Scope

This chunk covers the main body of GCC's OpenMP/OpenACC lowering pass for many GIMPLE OMP constructs. It begins in the middle of `lower_oacc_head_mark` and then defines lowering helpers for OpenACC loop markers, exception wrapping, OpenMP worksharing constructs, task reductions, ordered/scan constructs, critical regions, loop lowering, task/parallel lowering, target mapping, interop, teams, the recursive `lower_omp` dispatcher, the `omplower` pass entry point, and the structured-block diagnostic pass.

The chunk ends after `make_pass_diagnose_omp_blocks` and includes the generated GTY header include.

## Public And Internal APIs Defined In This Chunk

- `lower_oacc_loop_marker`: emits `.UNIQUE (OACC_HEAD_MARK|OACC_TAIL_MARK, ...)` internal calls around OpenACC loop partitions.
- `lower_oacc_head_tail`: constructs OpenACC loop head/tail marker sequences, fork/join markers, and calls `lower_oacc_reductions`.
- `maybe_catch_exception`: wraps a lowered body in `GIMPLE_TRY_CATCH` with `GIMPLE_EH_MUST_NOT_THROW` when exceptions are enabled.
- `maybe_add_implicit_barrier_cancel`: appends cancellation handling to implicit barriers for worksharing constructs inside cancellable parallel regions.
- `omp_task_reductions_find_first`, `omp_task_reduction_iterate`, `lower_omp_task_reductions`: discover and lower task reduction/reduction clauses into runtime registration arrays and merge/destructor loops.
- Construct-specific lowering routines:
  - `lower_omp_sections`
  - `lower_omp_single_simple`
  - `lower_omp_single_copy`
  - `lower_omp_single`
  - `lower_omp_scope`
  - `lower_omp_dispatch`
  - `lower_omp_master`
  - `lower_omp_taskgroup`
  - `lower_omp_ordered_clauses`
  - `lower_omp_ordered`
  - `lower_omp_scan`
  - `lower_omp_critical`
  - `lower_omp_for_lastprivate`
  - `lower_omp_for_scan`
  - `lower_oacc_private_marker`
  - `lower_omp_for`
  - `lower_omp_taskreg`
  - `lower_omp_target`
  - `lower_omp_interop`
  - `lower_omp_teams`
- Task copy support:
  - `struct omp_taskcopy_context`
  - `task_copyfn_copy_decl`
  - `task_copyfn_remap_type`
  - `create_task_copyfn`
- Depend and iterator lowering:
  - `lower_depend_clauses`
  - `lower_omp_map_iterator_expr`
  - `lower_omp_map_iterator_size`
- Regimplification helpers:
  - `lower_omp_regimplify_p`
  - `struct lower_omp_regimplify_operands_data`
  - `lower_omp_regimplify_operands_p`
  - `lower_omp_regimplify_operands`
- Recursive pass driver:
  - `lower_omp_1`
  - `lower_omp`
  - `execute_lower_omp`
  - `pass_lower_omp`
  - `make_pass_lower_omp`
- Structured-block diagnostics:
  - `diagnose_sb_0`
  - `diagnose_sb_1`
  - `diagnose_sb_2`
  - `diagnose_omp_structured_block_errors`
  - `pass_diagnose_omp_blocks`
  - `make_pass_diagnose_omp_blocks`

## OpenACC Loop Markers And Privatization

The chunk begins inside `lower_oacc_head_mark`, after earlier code has already set up the `.UNIQUE (OACC_HEAD_MARK, ...)` argument vector. The visible part interprets loop clauses into `OLF_*` tag bits:

- `OMP_CLAUSE_WORKER`, `OMP_CLAUSE_VECTOR`, and earlier `GANG` clauses set `OLF_DIM_*` bits and increase the partitioning `levels`.
- `SEQ`, `AUTO`, `INDEPENDENT`, `TILE`, and `REDUCTION` set non-dimension loop flags.
- A `gang_static` expression is remapped through `build_outer_var_ref` when it is a declaration.
- OpenACC context is validated with `enclosing_target_ctx`, `is_oacc_parallel_or_serial`, `is_oacc_kernels`, and `is_oacc_kernels_decomposed_part`.
- Loops in `parallel` or `serial` are implicitly independent; decomposed kernels loops are asserted to have explicit `seq` or `independent` and no `auto`.
- Tiled loops force three levels; otherwise the code ensures at least one level, or two for potentially automatic partitioning.

`lower_oacc_head_tail` builds the complete marker protocol:

- Creates a `.data_dep` temporary initialized to zero.
- Calls `lower_oacc_head_mark` to emit the initial `OACC_HEAD_MARK`.
- Optionally patches a previously built private marker call so that it writes and consumes the same data-dependency variable.
- For each partitioning level, constructs `IFN_UNIQUE_OACC_FORK` and `IFN_UNIQUE_OACC_JOIN` calls using a placeholder `place = -1`.
- Emits nested head/tail markers and inserts reduction handling by calling `lower_oacc_reductions`.
- Ends with final head and tail markers with no follow-on argument.

OpenACC privatization support is handled later by:

- `oacc_privatization_candidate_p`, which filters candidates to addressable `VAR_DECL`s and excludes static, external, artificial, and non-addressable block declarations.
- `oacc_privatization_scan_clause_chain`, which scans `private` clauses and pushes remapped declarations into `ctx->oacc_privatization_candidates`.
- `oacc_privatization_scan_decl_chain`, which scans bind-local declarations.
- `lower_oacc_private_marker`, which emits `.UNIQUE (OACC_PRIVATE, 0, -1, &decl...)` or lets the caller patch the level argument for loop or target reduction contexts.

## Exception And Cancellation Handling

`maybe_catch_exception` enforces OpenMP/OpenACC structured block semantics under exception-enabled builds. It creates an EH cleanup action through `lang_hooks.eh_protect_cleanup_actions` when available, otherwise uses `BUILT_IN_TRAP`, and wraps the body in `GIMPLE_TRY_CATCH`.

`maybe_add_implicit_barrier_cancel` modifies a `GIMPLE_OMP_RETURN` for non-`nowait` worksharing constructs nested in a cancellable parallel region:

- It sets a temporary LHS on the return.
- It branches to the enclosing parallel context's `cancel_label` when the return value indicates cancellation.
- It traverses through `TASKGROUP` and `SCOPE` but stops at unrelated constructs.

`lower_omp_1` also rewrites explicit `GOMP_barrier`, `GOMP_cancel`, and `GOMP_cancellation_point` calls:

- `GOMP_barrier` becomes `GOMP_barrier_cancel` inside cancellable regions.
- Cancellation calls receive a temporary LHS and a conditional jump to the current cancellation label.
- A cancellation point in a non-cancellable context is replaced with `NOP`.

## Worksharing, Scope, Single, Master, And Dispatch Lowering

`lower_omp_sections` lowers sections by:

- Setting up task reduction temporaries if reduction clauses require registration.
- Lowering lastprivate conditional clauses and input clauses.
- Creating a `.section` control temporary.
- Recursively lowering each section body and inserting `GIMPLE_OMP_RETURN`.
- Marking the last section and emitting lastprivate handling.
- Emitting reduction output clauses, optionally guarded by `GOMP_atomic_start`/`GOMP_atomic_end`.
- Appending cancellation label, destruction list, exception wrapper, final `GIMPLE_OMP_RETURN`, task-reduction cleanup, and implicit-barrier cancellation.

`lower_omp_single` supports two paths:

- `lower_omp_single_simple` emits a `GOMP_single_start` call and conditionally runs the body.
- `lower_omp_single_copy` handles `copyprivate` by creating sender/receiver temporaries, calling `GOMP_single_copy_start`, copying out/in through generated record fields, and calling `GOMP_single_copy_end`.

`lower_omp_scope` follows the same bind-body pattern as sections/single but uses `GOMP_scope_start` for task reductions, lowers body and reductions, appends `GIMPLE_OMP_RETURN`, and handles implicit-barrier cancellation.

`lower_omp_dispatch` is minimal: it replaces the dispatch node with a bind containing the recursively lowered dispatch body wrapped by `maybe_catch_exception`.

`lower_omp_master` and `GIMPLE_OMP_MASKED` use `omp_get_thread_num` and an optional `filter` clause to guard the body, then append `GIMPLE_OMP_RETURN(true)`.

## Task Reduction Lowering

Task reduction handling is one of the highest-risk pieces in this chunk.

`lower_omp_task_reductions`:

- Selects `OMP_CLAUSE_TASK_REDUCTION` for `OMP_TASKGROUP`, otherwise `OMP_CLAUSE_REDUCTION`.
- Detects worksharing constructs under cancellable parallel regions and reserves fields for cancellation state.
- Builds a runtime record type containing one field per reduction private value plus a following boolean initialized flag.
- Uses two passes via `omp_task_reduction_iterate` to separate fixed-size declarations from `MEM_REF` or variable-sized cases.
- Builds an array of `pointer_sized_int_node` entries with runtime metadata: count, record size rounded to cache line, alignment, and per-reduction original address/field offset/extra slots.
- Populates `ctx->task_reductions` and `ctx->task_reduction_map`.
- Emits end-time loops over threads or selected current-thread data for cancellation.
- For each initialized reduction slot, merges into the original value, handles array sections, user-defined reductions via placeholder remapping, and emits language-specific destructors.
- Registers with `GOMP_taskgroup_reduction_register` for taskgroups, stores the array address into `_reductemp_` for other constructs, then unregisters with either `GOMP_workshare_task_reduction_unregister` or `GOMP_taskgroup_reduction_unregister`.
- Clobbers the metadata array after unregistering.

The merge path distinguishes scalar, array/MEM_REF, by-reference, cancellation-with-destructor, and user-defined reduction cases. It temporarily sets `DECL_VALUE_EXPR` on placeholders and on privatized declarations, then restores or clears them.

## Ordered And Scan Lowering

`lower_omp_ordered_clauses` contains disabled folding logic for adjacent `ordered depend(sink:...)` clauses. If enabled, it would merge adjacent sink clauses and compute a folded dependence vector using GCD/minimum rules, while rejecting unsupported collapsed loops, non-constant steps, invalid offsets, or wrong-direction dependencies. In this chunk, `lower_omp_ordered` has `if (0)` around the call, so standalone ordered clauses are not folded here.

`lower_omp_ordered` lowers non-standalone ordered regions:

- Emits either `GOMP_ordered_start/end` runtime calls or SIMD internal calls `IFN_GOMP_SIMD_ORDERED_START/END`.
- For maybe-SIMT SIMD ordered regions, uses `IFN_GOMP_SIMT_LANE`, `IFN_GOMP_SIMT_ORDERED_PRED`, and `IFN_GOMP_SIMT_VOTE_ANY` to iterate active lanes.
- Recursively lowers and exception-wraps the ordered body.

`lower_omp_scan` lowers `GIMPLE_OMP_SCAN` regions for inclusive/exclusive scans:

- Swaps scan marker order for exclusive scans when needed.
- Detects SIMD, for, and combined for-simd contexts.
- Handles SIMD lane selection via `IFN_GOMP_SIMD_LANE`.
- For `reduction(inscan:...)`, it emits initializer, merge, copy, and assignment code for both built-in reductions and user-defined reductions.
- It updates `DECL_VALUE_EXPR` for placeholders and private reduction variables, and for exclusive SIMD scans it can leave a value expression pointing at the per-lane prior value.
- For simple SIMD scans not combined with `for simd`, it replaces the scan node with the lowered body plus generated pre-sequence.

`lower_omp_for_scan` implements the full worksharing scan transform. It splits one logical loop into two worksharing loops, creates `_scantemp_` clauses for shared and per-thread arrays, emits local scan storage, performs a work-efficient prefix scan across thread results with barriers and overflow-checked multiplication, and emits a second loop for the user-visible scan phase. It has special handling for combined `for simd`, user-defined reductions, exclusive vs inclusive scans, and final last-value propagation.

## Critical, Lastprivate, And Loop Lowering

`lower_omp_critical` maps unnamed critical regions to `GOMP_critical_start/end` and named regions to `GOMP_critical_name_start/end`. Named critical regions use a GC-tracked `critical_name_mutexes` map from the source name to a generated static/common pointer variable. If the current function or an enclosing context is offloadable, the mutex variable is marked offloadable.

`lower_omp_for_lastprivate` emits the condition and iterator initialization required for `lastprivate` clauses:

- It flips the loop condition to detect the logically last iteration.
- It prefers strict equality for unit steps to help optimization.
- For collapsed combined loops, it may fetch outer loop temporaries from `_looptemp_` clauses in the enclosing task/parallel context.
- It calls `lower_lastprivate_clauses` and initializes the iterator to avoid accidental lastprivate execution by threads with no iterations.

`lower_omp_for` is the central loop lowering routine:

- Scans OpenACC clause and bind declarations for privatization candidates.
- Lowers pre-body and moves inner bind vars into the new outer bind.
- For combined loops, creates `_looptemp_` clauses or reuses outer/taskreg/SIMT temporaries.
- Handles task reductions by injecting `_reductemp_` and calling `lower_omp_task_reductions`.
- Lowers conditional lastprivate, input clauses, pre-body, body, and loop bounds.
- Converts non-invariant loop initial/final/increment operands into temporaries with `get_formal_tmp_var`.
- Extracts loop data with `omp_extract_for_data`.
- Emits OpenACC head/tail marker sequences outside kernels regions.
- Handles `linear` clauses, scan transforms, the loop body, `GIMPLE_OMP_CONTINUE`, reductions, critical reduction lists, cancellation labels, destructors, task-reduction cleanup, implicit barrier cancellation, OpenACC tail markers, and bind variable finalization.

## Task, Parallel, Depend, And Copy Function Lowering

`check_combined_parallel` detects whether a parallel body contains only one worksharing construct so `lower_omp_taskreg` can mark a non-combined `GIMPLE_OMP_PARALLEL` as combined.

`create_task_copyfn` constructs the copy function for OpenMP tasks with separate sender/receiver record types:

- It may remap record types if fields have variably modified types.
- It initializes remapped temporaries used by field sizes and offsets.
- It copies shared pointers, reductions, in-reductions, firstprivates, `_looptemp_`, `_reductemp_`, and private outer references from source to destination records.
- It supports allocator-based firstprivate construction using `GOMP_alloc`.
- It handles VLA firstprivates in a final pass and updates pointer fields to point at copied VLA data.
- It finalizes the child function body with a return statement; actual finalization is deferred to `finalize_task_copyfn` outside this chunk.

`lower_depend_clauses` lowers `depend` clauses into a compact runtime dependency array:

- Counts dependency kinds: inout/out, mutexinoutset, in, depobj, and inoutset.
- Builds a temporary pointer array with header counts and dependency addresses.
- Handles `inoutset` by adding an extra address/kind pair using `GOMP_DEPEND_INOUTSET`.
- Replaces the original clause list head with a synthetic `OMP_CLAUSE_DEPEND_LAST` whose decl is the array address.
- Clobbers the array in the output sequence.

`lower_omp_taskreg` lowers `parallel` and `task`:

- It handles taskwait-with-depend as a special bind-only path.
- It creates task copy functions when a separate shared record exists.
- It registers taskloop or parallel task reductions when needed.
- It lowers input, body, reduction, send, and shared-var clauses.
- It records local variables into the child function.
- It builds sender data records and sets the task/parallel data argument.
- It wraps the child body in exception handling and appends `GIMPLE_OMP_RETURN`; tasks also receive `GIMPLE_OMP_CONTINUE`.
- If depend/task-reduction wrappers exist, it nests the lowered bind inside `dep_bind`.

## Target Mapping Lowering

`lower_omp_target` lowers target, target data, target update, OpenACC data/compute constructs, and related enter/exit/declare forms. It is the largest routine in this chunk.

Main control flow:

- Determines whether the construct is offloaded and whether it is a data region based on `gimple_omp_target_kind`.
- Moves `in_reduction` clauses to the end for target regions.
- Ensures offload tables are emitted if target constructs imply `requires target`.
- Creates a dependency bind if `depend` or moved `in_reduction` clauses exist.
- For offloaded regions, extracts the child bind/body; for data regions, uses the target body directly.
- First pass over clauses counts map entries, sets up receiver-side `DECL_VALUE_EXPR`s, handles private/firstprivate allocation, OpenACC firstprivate mapping, use-device/has-device/is-device clauses, and deep mapping counts.
- Recursively lowers the target body, with `target_nesting_level` tracking offload nesting.
- If a record type exists, creates the sender record and associated size/kind arrays; for deep mapping, dynamically allocates flexible arrays and emits offset bookkeeping.
- Second pass over clauses fills sender address slots, size constructors, and kind constructors, including iterator clauses through `lower_omp_map_iterator_expr` and `lower_omp_map_iterator_size`.
- For dynamic size/kind arrays, emits explicit initialization, `memcpy`, clobbers, and frees.
- Emits receiver setup inside offloaded/data region bodies, including firstprivate/private allocation, by-reference handling, optional argument guards, device pointer/address handling, and delayed firstprivate pointer/reference fixups.
- For OpenACC offloaded regions, treats region-level reductions as a dummy gang loop and uses `lower_oacc_reductions`.
- Inserts iterator loops before the replacement bind, then replaces the original target statement with a bind containing input sequence, target statement, and output sequence.

Deep mapping support is partially visible:

- `lang_hooks.decls.omp_deep_mapping_cnt` contributes dynamic counts.
- Iterator plus deep mapping is rejected with `sorry`.
- `lang_hooks.decls.omp_deep_mapping` fills dynamic host address, size, kind, and offset arrays.
- Several branches assume flexible array record layout and call `malloc`, `free`, and `memcpy`.

## Interop And Teams Lowering

`lower_omp_interop_action_clauses` groups `init`, `use`, or `destroy` interop clauses into temporary arrays. For `init`, it also builds arrays for target/targetsync flags and optional `prefer_type` pointers.

`lower_omp_interop`:

- Collects `init`, `use`, `destroy`, `nowait`, `depend`, and `device` clauses.
- Lowers depend clauses with `lower_depend_clauses`.
- Defaults the device to `GOMP_DEVICE_DEFAULT_OMP_61`.
- Emits a single `GOMP_interop` call with eleven arguments.
- Wraps the generated sequence in a bind and appends context block variables.

`lower_omp_teams`:

- Lowers `num_teams` lower/upper bounds and `thread_limit`.
- Calls `GOMP_teams4` in a loop using a `first` flag.
- Runs the teams body only when the runtime call returns true.
- Lowers input clauses, body, reductions, destructors, appends `GIMPLE_OMP_RETURN(true)`, and loops back to request another team execution until the runtime returns false.

## Recursive Dispatcher And Pass Entry

`lower_omp_regimplify_p` marks statements for regimplification when operands reference declarations with `DECL_VALUE_EXPR`, addressable vars tracked by `make_addressable_vars`, or stale `ADDR_EXPR` invariants.

`lower_omp_regimplify_operands` temporarily remaps `omp_member_access_dummy_var` value expressions while calling `gimple_regimplify_operands`, then restores them.

`lower_omp_1` is the dispatcher for individual statements:

- Recurses into generic containers (`CATCH`, `TRY`, `ASSUME`, `TRANSACTION`, `BIND`).
- Fetches the registered `omp_context` with `maybe_lookup_ctx`.
- Creates cancellation labels for cancellable constructs.
- Dispatches each GIMPLE OMP statement to the relevant lowering function.
- Replaces `GIMPLE_OMP_STRUCTURED_BLOCK` with its lowered body.
- Handles cancellation built-ins and lastprivate conditional tracking on assignments.
- Regimplifies statements after remapping or removes unnecessary clobbers for privatized local addressable variables.

`lower_omp` iterates a sequence and calls `lower_omp_1`, then folds statements inside target/taskreg nesting. It preserves and restores `input_location`.

`execute_lower_omp` is the main pass implementation:

- Exits early if OpenMP/OpenACC/OpenMP SIMD are all disabled.
- Creates `all_contexts`, scans the function with `scan_omp`, finishes taskreg scans, and lowers the body when contexts exist.
- Frees context trees and bitmaps.
- Removes artificial member-access dummy variables for methods.
- Finalizes task copy functions recorded in `task_cpyfns`.
- Provides `PROP_gimple_lomp | PROP_gimple_lomp_dev`.

## Structured Block Diagnostic Pass

The diagnostic pass is separate from `omplower` and is intended to be run earlier by front ends after gimplification.

`diagnose_sb_1` builds a minimal map from labels to their containing OpenMP/OpenACC structured block context by walking OMP bodies and `GIMPLE_OMP_FOR` pre-bodies/bodies.

`diagnose_sb_2` walks branches, gotos, switches, asm labels, and returns. It compares the branch context with the destination label context and calls `diagnose_sb_0`.

`diagnose_sb_0` reports either invalid entry or invalid branch to/from an OpenMP/OpenACC structured block, replaces the offending branch with `NOP`, and returns whether an error was emitted.

The pass gate enables it for OpenACC, OpenMP, or OpenMP SIMD.

## State Mutations And Shared Data

- `ctx->block_vars` are repeatedly appended into newly created bind nodes and recorded into child functions.
- `ctx->record_type`, `ctx->srecord_type`, `ctx->sender_decl`, and `ctx->receiver_decl` are created or patched by single/copyprivate, task/parallel, and target lowering paths.
- `ctx->cancel_label` is created by `lower_omp_1` and consumed by barrier/cancellation paths.
- `ctx->task_reductions` and `ctx->task_reduction_map` are created by `lower_omp_task_reductions`.
- `ctx->oacc_privatization_candidates` is populated by scans and consumed by `lower_oacc_private_marker`.
- `ctx->lastprivate_conditional_map` is consulted by assignment lowering to update conditional lastprivate temporaries.
- Reduction clauses' `OMP_CLAUSE_REDUCTION_GIMPLE_INIT`, `OMP_CLAUSE_REDUCTION_GIMPLE_MERGE`, placeholders, and decl placeholders are sometimes cleared after being lowered.
- `DECL_VALUE_EXPR` and `DECL_HAS_VALUE_EXPR_P` are temporarily and permanently changed in many paths for privatized variables, placeholders, target receivers, member-access dummy variables, and scan reductions.
- `critical_name_mutexes` is a GC-managed global map from named critical identifiers to generated lock variables.
- `task_cpyfns` receives task statements whose copy functions must be finalized after lowering.
- `target_nesting_level` and `taskreg_nesting_level` affect post-lowering folding.
- `all_contexts`, `make_addressable_vars`, `global_nonaddressable_vars`, `all_labels`, `offload_vars`, `g->have_offload`, and `omp_requires_mask` are global/pass-level state touched here.

## Runtime, Internal Function, And Hook Dependencies

Runtime built-ins used in this chunk include:

- OpenMP runtime calls: `GOMP_cancel`, `GOMP_single_start`, `GOMP_single_copy_start`, `GOMP_single_copy_end`, `GOMP_scope_start`, `GOMP_atomic_start`, `GOMP_atomic_end`, `GOMP_taskgroup_start`, `GOMP_taskgroup_reduction_register`, `GOMP_taskgroup_reduction_unregister`, `GOMP_workshare_task_reduction_unregister`, `GOMP_ordered_start`, `GOMP_ordered_end`, `GOMP_critical_start`, `GOMP_critical_end`, `GOMP_critical_name_start`, `GOMP_critical_name_end`, `GOMP_interop`, `GOMP_teams4`, `GOMP_alloc`, `GOMP_free`.
- Query/runtime helpers: `omp_get_thread_num`, `omp_get_num_threads`, `malloc`, `free`, `memcpy`, `alloca_with_align`.
- Internal functions: `IFN_UNIQUE`, `IFN_GOMP_SIMD_ORDERED_START`, `IFN_GOMP_SIMD_ORDERED_END`, `IFN_GOMP_SIMT_LANE`, `IFN_GOMP_SIMT_ORDERED_PRED`, `IFN_GOMP_SIMT_VOTE_ANY`, `IFN_GOMP_SIMD_LANE`, `IFN_MUL_OVERFLOW`.

Language hooks used include:

- `lang_hooks.eh_protect_cleanup_actions`
- `lang_hooks.types.make_type`
- `lang_hooks.decls.omp_clause_dtor`
- `lang_hooks.decls.omp_clause_assign_op`
- `lang_hooks.decls.omp_clause_default_ctor`
- `lang_hooks.decls.omp_clause_copy_ctor`
- `lang_hooks.decls.omp_deep_mapping_cnt`
- `lang_hooks.decls.omp_deep_mapping`
- `lang_hooks.decls.omp_array_data`
- `lang_hooks.decls.omp_array_size`

Core helper dependencies include context lookup/remapping, clause lowering, reduction lowering, OpenACC/OpenMP classification, loop extraction, gimplification, tree folding, and varpool/cgraph offload marking.

## Risks And Fragile Areas

- The chunk relies heavily on temporary `DECL_VALUE_EXPR` rewrites. Missed restoration can corrupt later lowering or debug/offload state.
- Task reduction lowering has complex interleavings among cancellation, destructors, array reductions, by-reference variables, and user-defined reductions.
- `lower_omp_for_scan` mutates and duplicates loop bodies, scan bodies, clauses, and contexts. Combined `for simd` handling depends on correct matching of copied scan statements.
- Target mapping has many map-kind special cases, especially Fortran descriptors, optional arguments, iterator maps, deep mapping, `firstprivate` pointer/reference fixups, and OpenACC differences.
- `lower_depend_clauses` rewrites the clause chain by prepending `OMP_CLAUSE_DEPEND_LAST`; consumers must understand that the original depend clauses are still chained after the synthetic one.
- Named critical lowering creates static/common lock variables and must mark them offloadable when needed; missing this can break offloaded critical regions.
- OpenACC privatization excludes artificial variables and non-addressable variables by design; changing candidate criteria can affect GPU sharing semantics.
- The disabled `lower_omp_ordered_clauses` folding path contains nontrivial logic but is not active. If enabled later, it needs CFG/dominator-aware validation as the FIXME notes.
- Deep mapping plus iterators is explicitly unsupported, and constant `deep_map_cnt` currently reaches `gcc_unreachable`.
- `lower_omp_1` has broad regimplification behavior after many transformations; interactions with clobbers and privatized SIMD locals are intentionally special-cased.

## Unresolved Cross-Chunk References

The chunk calls or depends on definitions outside this line range:

- Earlier OpenACC marker setup: the beginning of `lower_oacc_head_mark`, definitions of `OLF_*`, `GOMP_DIM_*`, and `lower_oacc_reductions`.
- Context creation and lookup: `scan_omp`, `scan_omp_target`, `scan_omp_teams`, `finish_taskreg_scan`, `delete_omp_context`, `maybe_lookup_ctx`, `lookup_decl`, `lookup_decl_in_outer_ctx`, `maybe_lookup_decl`, `maybe_lookup_field`, `insert_decl_map`, `build_receiver_ref`, `build_sender_ref`, `build_outer_var_ref`, and `remap_type`.
- Clause lowering helpers: `lower_rec_input_clauses`, `lower_send_clauses`, `lower_send_shared_vars`, `lower_reduction_clauses`, `lower_lastprivate_clauses`, `lower_lastprivate_conditional_clauses`, `lower_copyprivate_clauses`, `lower_private_allocate`, and `maybe_remove_omp_member_access_dummy_vars`.
- OpenMP/OpenACC classification helpers: `is_gimple_omp_oacc`, `is_gimple_omp_offloaded`, `is_omp_target`, `is_task_ctx`, `is_taskreg_ctx`, `is_parallel_ctx`, `is_oacc_parallel_or_serial`, `is_oacc_kernels`, `is_oacc_kernels_decomposed_part`, `ctx_in_oacc_kernels_region`, `omp_maybe_offloaded_ctx`, and `enclosing_target_ctx`.
- Loop analysis helpers and data types: `omp_for_data`, `omp_for_data_loop`, `omp_extract_for_data`, `omp_build_barrier`, and non-rectangular/collapsed loop conventions.
- Reduction helpers: `omp_reduction_init`, `omp_privatize_by_reference`, placeholder conventions, and `OMP_CLAUSE_REDUCTION_*` accessors.
- Target iterator helpers: `enter_omp_iterator_loop_context`, `exit_omp_iterator_loop_context`, and target iterator loop storage.
- Task copy finalization: `finalize_task_copyfn` runs after lowering but is defined outside this chunk.
- Member-access dummy handling: `omp_member_access_dummy_var`, `remove_member_access_dummy_vars`, and `unshare_and_remap`.
- Pass/global state definitions: `all_contexts`, `taskreg_contexts`, `task_cpyfns`, `target_nesting_level`, `taskreg_nesting_level`, `make_addressable_vars`, `global_nonaddressable_vars`, `omp_requires_mask`, `offload_vars`, and global state object `g`.

## Chunk Boundary Notes

- The requested range starts after the signature and first `GANG` case of `lower_oacc_head_mark`; the report includes behavior visible from line 8343 onward plus the immediately preceding signature only to identify the partial function.
- The chunk contains the complete `lower_omp_target` body and the complete pass entry/diagnostic pass definitions.
- The range ends after the structured-block diagnostic pass factory and `#include "gt-omp-low.h"`, so no later per-file merge report is written here.


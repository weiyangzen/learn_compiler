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

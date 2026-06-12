# Research: sources/gcc/gcc/fortran/trans-openmp.cc

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_96c3d7fda0c4_0001: lines 1-8131
- chunk_13c96d570d6f_0002: lines 8132-10482

## Synthesized Findings

### chunk_96c3d7fda0c4_0001 lines 1-8131

# Chunk Research: chunk_96c3d7fda0c4_0001

Source path: `sources/gcc/gcc/fortran/trans-openmp.cc`  
Line range: 1-8131

## Scope And Role

This chunk is the opening 8,131 lines of GCC Fortran's OpenMP/OpenACC lowering file. It translates front-end `gfc_code`, `gfc_omp_clauses`, `gfc_omp_namelist`, symbols, expressions, array descriptors, allocatable components, and polymorphic class containers into GCC `tree` OpenMP/OpenACC nodes, `OMP_CLAUSE_*` lists, and GIMPLE helper sequences.

The chunk covers:

- Language hook helpers for OpenMP sharing, mapping, privatization, optional arguments, scalar detection, allocatable detection, debug clauses, descriptor data/size access, and type-size firstprivatization.
- Constructor, copy-constructor, assignment, linear-constructor, and destructor hooks for private/firstprivate/lastprivate/linear/reduction/copyin clauses involving Fortran allocatables, allocatable components, class pointers, and polymorphic non-pointers.
- Deep mapping support for Fortran derived types with allocatable components and polymorphic objects on OpenMP target constructs.
- Translation of almost all Fortran OpenMP/OpenACC clause forms into generic GCC `OMP_CLAUSE_*` trees, including complicated map/descriptor/array-section handling.
- Translation of several executable constructs: OpenACC parallel/kernels/serial/data/host_data/update/enter/exit/cache/wait, OpenMP allocators, assume, atomic, barrier, cancel, cancellation point, critical, do/simd/distribute/loop/taskloop forms via `gfc_trans_omp_do`, OpenACC combined loop constructs, depobj, dispatch, error, flush, master, masked, ordered, and parallel.
- The beginning of combined-construct clause splitting through `gfc_split_omp_clauses`. The line range ends mid-function after handling `EXEC_OMP_PARALLEL_MASKED`, so the complete split matrix and later construct translators are outside this chunk.

## APIs And Entry Points

OpenMP language hook helpers:

- `gfc_omp_is_allocatable_or_ptr`, `gfc_omp_allocatable_p`, `gfc_omp_scalar_p`, and `gfc_omp_scalar_target_p` classify Fortran decls for OpenMP scalar, pointer, allocatable, and target-attribute behavior.
- `gfc_omp_check_optional_argument` returns either an optional argument decl or an expression/hidden boolean argument usable for `present` checks. It handles assumed-shape saved descriptors and `VALUE` scalars with hidden present arguments.
- `gfc_omp_array_data` and `gfc_omp_array_size` expose descriptor data pointers and byte sizes. `gfc_omp_array_size` emits guarded size computation for allocatable/pointer descriptors whose data pointer can be null.
- `gfc_omp_privatize_by_reference`, `gfc_omp_predetermined_sharing`, `gfc_omp_predetermined_mapping`, `gfc_omp_report_decl`, `gfc_omp_private_outer_ref`, `gfc_omp_disregard_value_expr`, `gfc_omp_private_debug_clause`, and `gfc_omp_firstprivatize_type_sizes` are hook-style helpers used by generic gimplification/lowering to adapt Fortran semantics.
- `gfc_omp_finish_clause` rewrites `OMP_CLAUSE_MAP` nodes for pointer/reference/descriptor cases, adds hidden pointer/descriptor map clauses, handles optional arguments with conditional temporaries, computes map sizes, and records `GFC_DECL_SAVED_DESCRIPTOR` on size temporaries for later deep mapping.
- `gfc_omp_deep_mapping_p`, `gfc_omp_deep_mapping_cnt`, and `gfc_omp_deep_mapping` are the three visible deep-mapping hooks. They detect derived/polymorphic objects needing extra mappings, count runtime mapping slots, and emit assignments into target data/sizes/kinds arrays.

Clause special member hooks:

- `gfc_omp_clause_default_ctor`, `gfc_omp_clause_copy_ctor`, `gfc_omp_clause_assign_op`, `gfc_omp_clause_linear_ctor`, and `gfc_omp_clause_dtor` generate trees that initialize, copy, assign, linearly adjust, or destroy private OpenMP copies.
- These APIs special-case allocatable arrays/scalars, derived types with allocatable components, class pointers, associate variables, and polymorphic scalar non-pointers.
- `gfc_walk_alloc_comps` recursively walks arrays and records to duplicate or deallocate allocatable components for the above hooks.

Internal clause translation helpers:

- `gfc_trans_omp_variable` converts a Fortran symbol into the correct backend decl or `declare simd` argument index. It handles function results, alternate entries, and fake result decls.
- `gfc_trans_omp_variable_list` builds simple list clauses from namelists.
- `gfc_trans_omp_reduction_list` and `gfc_trans_omp_array_reduction_or_udr` build reduction/in_reduction/task_reduction clauses, including array reductions and user-defined reductions with generated init/merge bodies.
- `gfc_trans_omp_array_section` lowers map/to/from/cache array sections and elements into primary map clauses plus descriptor, pointer, and length helper clauses.
- `handle_iterator` builds iterator metadata for affinity/depend iterator clauses.
- `get_symbol_rooted_namelist` builds a symbol-keyed map list to avoid quadratic scans when checking overlapping map expressions.
- `gfc_map_array_descriptor` handles descriptor mapping for derived-type component arrays and may drop implicit full-array mappings when a smaller overlapping mapping is explicit.
- `gfc_trans_omp_clauses` is the central clause translator for both OpenMP and OpenACC.

Executable construct translators visible in full:

- `gfc_trans_omp_code`, `gfc_trans_oacc_construct`, `gfc_trans_oacc_executable_directive`, `gfc_trans_oacc_wait_directive`, `gfc_trans_omp_allocators`, `gfc_trans_omp_assume`, `gfc_trans_omp_atomic`, `gfc_trans_omp_barrier`, `gfc_trans_omp_cancel`, `gfc_trans_omp_cancellation_point`, `gfc_trans_omp_critical`, `gfc_trans_omp_do`, `gfc_trans_oacc_combined_directive`, `gfc_trans_omp_depobj`, `gfc_trans_omp_dispatch`, `gfc_trans_omp_error`, `gfc_trans_omp_flush`, `gfc_trans_omp_master`, `gfc_trans_omp_masked`, `gfc_trans_omp_ordered`, and `gfc_trans_omp_parallel`.
- `gfc_trans_omp_sections` and `gfc_trans_omp_workshare` are only forward-declared in this chunk.
- `gfc_split_omp_clauses` begins at the end of this range and is incomplete here.

## Control Flow

Map and descriptor lowering:

1. Front-end namelists are translated by `gfc_trans_omp_clauses`.
2. Simple symbol lists become direct `OMP_CLAUSE_*` nodes through `gfc_trans_omp_variable_list`.
3. Map clauses choose a `GOMP_MAP_*` kind from the Fortran map op, mark decls addressable, and branch heavily by whether the expression is a whole variable, array element/section, derived-type component, class object, descriptor, pointer, allocatable, optional argument, or deferred-length character.
4. Descriptor cases emit groups of clauses: the array data mapping, descriptor `TO_PSET` or release/delete clause, pointer attach/detach or pointer clause, and sometimes a character-length map.
5. For derived types with allocatable components, size temporaries are annotated with `GFC_DECL_SAVED_DESCRIPTOR`; later `gfc_omp_deep_mapping_int_p` recovers the original descriptor/entity from those temporaries.

Deep mapping flow:

1. `gfc_omp_deep_mapping_int_p` rejects OpenACC, unsupported map kinds, duplicate descriptor/data partner clauses, and objects without polymorphism or allocatable components.
2. `gfc_omp_deep_mapping_do` optionally creates a `n_deepmap` count variable, updates the original map kind from alloc/from to to/tofrom when allocatable components need descriptor copies, and guards optional arguments with a present check.
3. `gfc_omp_deep_mapping_item` optionally checks allocation status, maps the object's data pointer and pointer attachment pair, then descends through arrays, descriptors, class data, and derived-type components.
4. `gfc_omp_deep_mapping_map` writes two data entries and two kind/size entries into the target arrays, using `GOMP_MAP_ATTACH` or `GOMP_MAP_DETACH` depending on target kind.
5. `gfc_omp_deep_mapping_comps` recurses through allocatable scalar/array components, polymorphic components, and nested records with allocatable components.

Private/firstprivate lifecycle flow:

1. The generic OpenMP lowering asks Fortran hooks how to construct, copy, assign, linearly initialize, and destroy clause temporaries.
2. Non-allocatable plain data usually lowers to a simple `MODIFY_EXPR`.
3. Allocatable arrays/scalars allocate storage only when the original is allocated, copy descriptors, copy data with `memcpy`, duplicate allocatable components, or set null allocation state.
4. Derived types with allocatable components use `gfc_walk_alloc_comps` to traverse arrays and records recursively and call Fortran allocatable duplication/deallocation helpers.
5. Polymorphic scalar non-pointers copy vptr/len fields, allocate dynamic-size data, use `gfc_copy_class_to_class`, and finalize/free in the destructor path. Polymorphic arrays are explicitly rejected with `fatal_error`.

Reduction flow:

1. `gfc_trans_omp_reduction_list` creates reduction clauses and sets the reduction tree code from Fortran operators.
2. Arrays, allocatables, and user-defined reductions call `gfc_trans_omp_array_reduction_or_udr`.
3. That helper creates fake symbols/symtrees for the reduction variable, initial value, outer value, and possibly intrinsic combiner.
4. It translates generated Fortran assignments/calls into `OMP_CLAUSE_REDUCTION_INIT`, `OMP_CLAUSE_REDUCTION_MERGE`, and `OMP_CLAUSE_REDUCTION_PLACEHOLDER`.

Loop translation flow:

1. `gfc_trans_omp_do` chooses collapse depth from `collapse`, OpenACC `tile`, `sizes`, or `ordered(n)`.
2. It builds `TREE_VEC`s for init, condition, increment, and optional original decls.
3. Each `EXEC_DO` iterator is converted to trees. Unit-step loops become direct `dovar = from; dovar <=/>= to; dovar += step`; non-unit loops use a synthetic count variable and compute the Fortran iterator in the body.
4. Non-rectangular bounds are represented as `TREE_VEC[var, multiplier, offset]` when `gfc_nonrect_loop_expr` can identify a prior loop variable.
5. The body is translated inside a `BIND_EXPR`; inscan reductions split the body around `EXEC_OMP_SCAN`.
6. The result node is selected from `OMP_SIMD`, `OMP_FOR`, `OMP_DISTRIBUTE`, `OMP_LOOP`, `OMP_TASKLOOP`, `OACC_LOOP`, `OMP_TILE`, or `OMP_UNROLL`.

Atomic translation flow:

- `gfc_trans_omp_atomic` decodes memory-order and fail-order flags, recognizes read/write/update/capture/compare/swap forms, converts Fortran expressions to lvalue addresses and RHS trees, maps intrinsic operators to tree codes, wraps compare forms in conditional expressions, and emits `OMP_ATOMIC`, `OMP_ATOMIC_READ`, or capture nodes with memory-order and weak flags.

Combined clause splitting flow:

- The visible start of `gfc_split_omp_clauses` maps combined `EXEC_OMP_*` opcodes to split masks for SIMD, DO, PARALLEL, DISTRIBUTE, TEAMS, TARGET, TASKLOOP, and MASKED layers.
- It copies target, teams, distribute, parallel, do, simd, taskloop, private, firstprivate, lastprivate, reduction, in_reduction, linear, and allocate-related clause data into per-layer `gfc_omp_clauses` structures. The chunk ends before the function completes.

## State

Global/chunk-local state:

- `int ompws_flags` is a global OpenMP workshare-related flag declared near the top; its visible uses are outside this excerpt.
- `static vec<tree, va_heap, vl_embed> *doacross_steps` records non-unit ordered/doacross loop steps while `gfc_trans_omp_do` translates ordered collapsed loops. The function saves/restores the previous pointer and frees the temporary vector.
- `gfc_split_omp_clauses` uses `GFC_OMP_SPLIT_*` indices and `GFC_OMP_MASK_*` bitmasks to partition one parsed combined construct into per-layer clause structures.

Tree/GIMPLE state:

- Many helpers build `stmtblock_t` blocks and return `gfc_finish_block` trees or append to `gimple_seq` with `gimplify_assign`, `gimplify_and_add`, and `gimple_seq_add_stmt`.
- Clause chains are built in reverse with `gfc_trans_add_clause` and reversed at the end of `gfc_trans_omp_clauses`.
- Map handling can create extra `node2`, `node3`, `node4`, and `node5` clauses and chains them around the primary clause.
- Optional argument handling often introduces temporaries via `gfc_build_cond_assign_expr`, so absent optional arguments map null pointers or zero sizes.
- Descriptor deep-mapping state is smuggled through language-specific decl data on size temporaries: `GFC_DECL_SAVED_DESCRIPTOR`.

Fortran semantic state:

- `DECL_LANG_SPECIFIC`, `GFC_DECL_*`, `GFC_TYPE_ARRAY_*`, descriptor types, class containers, and symbol attributes (`allocatable`, `pointer`, `dimension`, `dummy`, `optional`, `target`, `omp_declare_target`, etc.) drive almost every decision.
- `gfc_current_locus` and `gfc_current_ns` are temporarily changed during array/user-defined reduction lowering and restored before return.
- `BLOCK_VARS` is updated by `handle_iterator` for iterator variables used in depend/affinity clauses.
- `TREE_ADDRESSABLE`, warning suppression, map flags, release descriptor flags, and runtime implicit map flags are set as side effects for later middle-end passes.

## Dependencies

GCC Fortran front-end dependencies:

- Uses `gfortran.h`, `trans.h`, `trans-stmt.h`, `trans-types.h`, `trans-array.h`, `trans-const.h`, `arith.h`, `constructor.h`, and `dependency.h` APIs for symbols, expressions, namespaces, descriptors, class data, array specs, allocatable duplication/deallocation, scalarizing loops, expression conversion, and dependency checks.
- Relies on Fortran-specific macros and helpers such as `GFC_DESCRIPTOR_TYPE_P`, `GFC_ARRAY_TYPE_P`, `GFC_CLASS_TYPE_P`, `GFC_DECL_GET_SCALAR_ALLOCATABLE`, `GFC_DECL_GET_SCALAR_POINTER`, `GFC_DECL_SAVED_DESCRIPTOR`, `gfc_full_array_size`, `gfc_conv_descriptor_*`, `gfc_class_*`, `gfc_duplicate_allocatable*`, `gfc_deallocate_with_status`, and `gfc_trans_assignment`.

GCC middle-end/OpenMP dependencies:

- Uses generic tree building/folding/gimplification APIs from `tree.h`, `fold-const.h`, `gimplify.h`, `gimplify-me.h`, `gimple.h`, `gimple-expr.h`, `gimple-iterator.h`, and `tree-ssa.h`.
- Uses OpenMP/OpenACC definitions from `gomp-constants.h`, `omp-general.h`, and `omp-low.h`, including `OMP_CLAUSE_*`, `OMP_*` tree codes, `GOMP_MAP_*` kinds, `GF_OMP_TARGET_KIND_*`, memory-order enums, and language hook contracts.
- Uses builtins such as `BUILT_IN_MALLOC`, `BUILT_IN_MEMCPY`, `BUILT_IN_FREE`, `BUILT_IN_GOMP_BARRIER`, `BUILT_IN_GOMP_CANCEL`, `BUILT_IN_GOMP_CANCELLATION_POINT`, `BUILT_IN_GOACC_WAIT`, `BUILT_IN_GOMP_ERROR`, `BUILT_IN_GOMP_WARNING`, `BUILT_IN_SYNC_SYNCHRONIZE`, and `BUILT_IN_ATOMIC_THREAD_FENCE`.

Diagnostics and options:

- Uses `diagnostic-core.h` with Fortran diagnostic style, `error_at`, `warning_at`, `sorry_at`, `fatal_error`, `gfc_error`, `warning`, `inform`, and option flags such as `OPT_Wopenmp`, `OPT_Wuninitialized`, `flag_openmp`, `flag_openmp_allocators`.

## Risks And Edge Cases

- Optional arguments are easy to mishandle: the code distinguishes direct optional pointer args, assumed-shape saved descriptors, and `VALUE` scalars with hidden present arguments. Wrong handling could map absent arguments or evaluate undefined descriptor temporaries.
- Descriptor mapping depends on exact helper-clause ordering and map kinds (`TO_PSET`, `POINTER`, `ALWAYS_POINTER`, `ATTACH_DETACH`, release/delete). Small changes can break middle-end grouping assumptions.
- Deep mapping has multiple acknowledged limitations: polymorphic mapping is warned or rejected for unlimited polymorphic cases, polymorphic arrays are unsupported in firstprivate hooks, and comments mention unresolved deferred-length string component sizing issues.
- `gfc_omp_replace_alloc_by_to_mapping` intentionally maps allocatable components as `to` for `alloc`/`from` cases to preserve descriptors and null pointer state; this is a performance/semantics tradeoff documented in comments.
- Several paths rely on `TREE_TYPE`, descriptor rank, and component metadata being precise. Bad front-end metadata can trigger `gcc_assert` or generate invalid pointer arithmetic.
- `gfc_trans_omp_array_reduction_or_udr` mutates UDR symbols and global namespace/locus state temporarily; missed restoration would affect subsequent lowering.
- `get_symbol_rooted_namelist` allocates copied namelist nodes for the temporary hash table; this chunk does not show explicit cleanup for that hash table/copies inside `gfc_trans_omp_clauses`.
- `gfc_trans_omp_dispatch` duplicates a backend decl and walks translated trees to replace the call. The helper contains a suspicious branch that appears to set `TREE_OPERAND(...)=dup_fn_decl` while handling an address expression, so surrounding code outside this chunk may be needed to judge whether this is intentional or a latent bug.
- The requested line range ends mid-`gfc_split_omp_clauses`, so conclusions about full combined-construct clause assignment are incomplete.

## Unresolved Cross-Chunk References

- Later lines define the rest of `gfc_split_omp_clauses`, plus the translators for combined OpenMP constructs using the split arrays (`gfc_trans_omp_do_simd`, `gfc_trans_omp_parallel_do`, `gfc_trans_omp_target`, teams/distribute/taskloop variants, etc.).
- Forward declarations `gfc_trans_omp_sections` and `gfc_trans_omp_workshare` are implemented later.
- Public dispatch entry points such as `gfc_trans_oacc_directive`, `gfc_trans_omp_directive`, `gfc_trans_omp_declare_simd`, declare variant/metadirective handling, and final file-level routing are outside this chunk.
- Uses of global `ompws_flags` and any workshare-specific interactions are not visible in this range.
- The full cleanup behavior for temporary map-clause hash structures and all split-clause ownership rules must be confirmed in later lines.


### chunk_13c96d570d6f_0002 lines 8132-10482

# Chunk Research: chunk_13c96d570d6f_0002

Source path: `sources/gcc/gcc/fortran/trans-openmp.cc`
Line range: 8132-10482

## Scope Summary

This chunk covers the back half of OpenMP clause splitting and a large set of Fortran OpenMP/OpenACC translation entry points in `trans-openmp.cc`. It starts in the middle of the `gfc_split_omp_clauses` switch, where combined OpenMP directives are decomposed into per-construct clause buckets, then defines helper translators for combined `do simd`, `parallel do`, `distribute`, `teams`, `target`, taskloop/master/masked combinations, target data/update/interop, and workshare. It also includes the OpenACC/OpenMP directive dispatchers, translation of `declare simd`, context selector lowering for `declare variant` and metadirective, `declare variant` validation/attribute attachment, allocation tracking call builders, and metadirective tree construction.

The requested range begins at line 8132 inside an already-open function and ends exactly at the end of `gfc_trans_omp_metadirective`. Several core helpers called from this chunk, including `gfc_trans_omp_do`, `gfc_trans_omp_clauses`, `gfc_trans_omp_code`, `gfc_trans_omp_parallel`, `gfc_trans_omp_masked`, and OpenACC construct translators, are defined outside this chunk.

## APIs And Entry Points

Functions defined or completed in this chunk:

- `gfc_split_omp_clauses(gfc_code *code, gfc_omp_clauses clausesa[])`, continued from earlier lines and closed at line 8620. This function is not fully visible in the chunk, but the visible portion handles combined OpenMP constructs from `parallel masked` through `teams loop`, distributes clause fields into `GFC_OMP_SPLIT_*` buckets, propagates implicit clauses, and validates/distributes `allocate` clauses.
- `gfc_trans_omp_do_simd(gfc_code *, stmtblock_t *, gfc_omp_clauses *, tree)`: builds nested `OMP_FOR`/SIMD translation for `do simd` and combined uses.
- `gfc_trans_omp_parallel_do(gfc_code *, bool is_loop, stmtblock_t *, gfc_omp_clauses *)`: translates `parallel do` and `parallel loop`, including combined `OMP_PARALLEL`.
- `gfc_trans_omp_parallel_do_simd(gfc_code *, stmtblock_t *, gfc_omp_clauses *)`: translates `parallel do simd`.
- `gfc_trans_omp_parallel_sections(gfc_code *)`, `gfc_trans_omp_parallel_workshare(gfc_code *)`: translate combined parallel sections/workshare by adding inner clauses with `nowait` and wrapping the result in `OMP_PARALLEL`.
- `gfc_trans_omp_scope(gfc_code *)`, `gfc_trans_omp_sections(gfc_code *, gfc_omp_clauses *)`, `gfc_trans_omp_single(gfc_code *, gfc_omp_clauses *)`, `gfc_trans_omp_task(gfc_code *)`, `gfc_trans_omp_taskgroup(gfc_code *)`, `gfc_trans_omp_taskwait(gfc_code *)`, and `gfc_trans_omp_taskyield(void)`: translate simpler OpenMP constructs into GENERIC OpenMP tree nodes or libgomp builtin calls.
- `gfc_trans_omp_distribute(gfc_code *, gfc_omp_clauses *)`: translates distribute combined with parallel do/do simd variants and wraps the body in `OMP_DISTRIBUTE`.
- `gfc_trans_omp_teams(gfc_code *, gfc_omp_clauses *, tree)`: translates teams, teams distribute, teams loop, and nested distribute variants, optionally merging externally pretranslated clauses.
- `gfc_trans_omp_target(gfc_code *)`: translates target and all target combined variants in this chunk, including target parallel, target parallel do/loop, target simd, and target teams variants.
- `gfc_trans_omp_taskloop(gfc_code *, gfc_exec_op)`: handles `taskloop simd` by wrapping the SIMD loop in `OMP_TASKLOOP`.
- `gfc_trans_omp_master_masked_taskloop(gfc_code *, gfc_exec_op)` and `gfc_trans_omp_parallel_master_masked(gfc_code *)`: translate master/masked taskloop combinations and their parallel combined forms.
- `gfc_trans_omp_target_data`, `gfc_trans_omp_target_enter_data`, `gfc_trans_omp_target_exit_data`, `gfc_trans_omp_target_update`, and `gfc_trans_openmp_interop`: translate executable target data/update/interop forms.
- `gfc_trans_omp_workshare(gfc_code *, gfc_omp_clauses *)`: lowers Fortran workshare bodies by walking child `gfc_code` statements and grouping scalar single-unit statements into `OMP_SINGLE`.
- `gfc_trans_oacc_declare(gfc_code *)` and `gfc_trans_oacc_directive(gfc_code *)`: dispatch OpenACC constructs to the relevant OpenACC or shared OpenMP lowering helpers.
- `gfc_trans_omp_directive(gfc_code *)`: central OpenMP directive dispatcher for executable OpenMP constructs.
- `gfc_trans_omp_declare_simd(gfc_namespace *)`: attaches `omp declare simd` attributes to procedure declarations.
- `gfc_trans_omp_set_selector(gfc_omp_set_selector *, locus)`: lowers parsed OpenMP context selector sets into middle-end trait selector trees.
- `gfc_trans_omp_declare_variant(gfc_namespace *, gfc_namespace *)`: validates and attaches `omp declare variant` metadata and variant-argument adjustment attributes.
- `gfc_omp_call_add_alloc(tree)` and `gfc_omp_call_is_alloc(tree)`: lazily build calls to `GOMP_add_alloc` and `GOMP_is_alloc`.
- `gfc_trans_omp_metadirective(gfc_code *)`: lowers OpenMP metadirective variants into an `OMP_METADIRECTIVE` tree.

The public-facing functions in this range are `gfc_trans_oacc_declare`, `gfc_trans_oacc_directive`, `gfc_trans_omp_directive`, `gfc_trans_omp_declare_simd`, `gfc_trans_omp_declare_variant`, `gfc_omp_call_add_alloc`, `gfc_omp_call_is_alloc`, and `gfc_trans_omp_metadirective`. Most other functions are `static` helpers used by these dispatchers or by earlier/later code in this file.

## Clause Splitting Logic

The visible `gfc_split_omp_clauses` section maps combined directive opcodes to a bitmask of component constructs and an `innermost` split bucket. For example:

- `EXEC_OMP_PARALLEL_MASKED` maps to parallel plus masked, with masked as innermost.
- `EXEC_OMP_PARALLEL_MASKED_TASKLOOP[_SIMD]` and master variants include parallel, masked/master, taskloop, and sometimes SIMD buckets.
- `EXEC_OMP_TARGET_PARALLEL_DO`, `EXEC_OMP_TARGET_PARALLEL_LOOP`, `EXEC_OMP_TARGET_TEAMS_DISTRIBUTE*`, and `EXEC_OMP_TARGET_TEAMS_LOOP` split target, teams, distribute, parallel, do, and SIMD components as appropriate.
- Standalone `EXEC_OMP_SIMD`, `EXEC_OMP_TARGET`, `EXEC_OMP_TEAMS`, `EXEC_OMP_TASKLOOP`, and similar constructs have `mask == 0`, so their full clause record is copied directly to the selected innermost bucket.

After selecting the mask, the function treats `EXEC_OMP_LOOP` family opcodes as "loop" variants rather than normal `do` variants. This affects where firstprivate, lastprivate, reduction, scheduling, and implicit clauses are placed.

Visible clause distribution rules include:

- Target-specific fields include `map`, `is_device_ptr`, `has_device_addr`, `device`, `thread_limit`, `uses_allocators`, `defaultmap`, target `if`, generic `if`, `nowait`, and `device_type`.
- Teams receives `num_teams_lower`, `num_teams_upper`, `thread_limit`, `shared`, and `default_sharing`.
- Distribute receives `dist_sched_kind`, `dist_chunk_size`, `collapse`, and order fields.
- Parallel receives `copyin`, `num_threads`, `proc_bind`, `shared`, `default_sharing`, parallel `if`, and generic `if`.
- Masked receives only `filter`.
- Do receives ordered/schedule/chunk/nowait fields for non-`loop` forms and always receives `bind`, `collapse`, and order fields when the do mask is present.
- SIMD receives `safelen`, `simdlen`, `aligned`, `collapse`, SIMD `if`, order fields, and generic `if`.
- Taskloop receives taskloop-specific scheduling and task attributes, `if`, `shared`, `default_sharing`, and `collapse`.
- `private`, `firstprivate`, `lastprivate`, reduction lists, `in_reduction`, and `linear` are assigned or duplicated according to OpenMP combined-construct rules documented in comments at lines 8446-8535.

After explicit distribution, `gfc_add_clause_implicitly` propagates firstprivate/lastprivate/reduction variables into outer shared or target mapping contexts. Combined parallel-do forms force `nowait` on the inner `do` bucket. The `allocate` clause is then distributed only to split constructs where the allocated symbol also appears in an explicit privatization-like list; otherwise an error is emitted.

## Directive Translation Control Flow

The directive translators share a common pattern:

- Start or initialize a `stmtblock_t`.
- Split combined clauses when no split array was supplied by an outer combined translator.
- Translate the relevant clause bucket with `gfc_trans_omp_clauses` when `flag_openmp` requires real OpenMP tree generation.
- Push a binding level before translating nested loop/body code when local declarations need to be scoped.
- Build GENERIC OpenMP nodes such as `OMP_PARALLEL`, `OMP_FOR`, `OMP_DISTRIBUTE`, `OMP_TEAMS`, `OMP_TARGET`, `OMP_TASKLOOP`, `OMP_MASKED`, `OMP_SCOPE`, `OMP_SECTIONS`, `OMP_SINGLE`, `OMP_TASK`, `OMP_TASKGROUP`, `OMP_TARGET_DATA`, `OMP_TARGET_ENTER_DATA`, `OMP_TARGET_EXIT_DATA`, `OMP_TARGET_UPDATE`, `OMP_INTEROP`, and `OMP_METADIRECTIVE`.
- Mark combined constructs with `OMP_*_COMBINED` flags where gimplification needs to understand nesting semantics.
- Add the resulting tree to the local block and free split clause copies when this helper allocated them.

Key nested flows:

- `gfc_trans_omp_do_simd` lowers the SIMD loop through `gfc_trans_omp_do(... EXEC_OMP_SIMD ...)`, then wraps it in an outer `OMP_FOR` carrying the `do` clauses.
- `gfc_trans_omp_parallel_do` translates the inner `do` or `loop` and wraps it in `OMP_PARALLEL`. If called without an outer block and the loop is unordered and not statically scheduled, it reuses the same block rather than pushing a separate binding level.
- `gfc_trans_omp_parallel_do_simd` translates `do simd`, then conditionally wraps it in `OMP_PARALLEL`.
- `gfc_trans_omp_distribute` delegates inner combined bodies to `gfc_trans_omp_parallel_do`, `gfc_trans_omp_parallel_do_simd`, or `gfc_trans_omp_do(... EXEC_OMP_SIMD ...)`, then builds `OMP_DISTRIBUTE`.
- `gfc_trans_omp_teams` either translates a plain teams body, lowers teams distribute/loop through `gfc_trans_omp_do`, or delegates more complex variants to `gfc_trans_omp_distribute`, then wraps in `OMP_TEAMS`.
- `gfc_trans_omp_target` handles plain target bodies directly, builds a nested `OMP_PARALLEL` for `target parallel`, delegates target parallel do/loop/simd to parallel helpers, and delegates target teams variants through `gfc_trans_omp_teams`. For target teams with `num_teams` or `thread_limit`, it pretranslates those teams clauses before entering the target construct because their expressions are evaluated before target entry.
- `gfc_trans_omp_master_masked_taskloop` builds the inner taskloop or taskloop-simd first, then wraps it in either `OMP_MASKED` with combined flag or `OMP_MASTER`.
- `gfc_trans_omp_parallel_master_masked` wraps master/masked or taskloop-combined bodies in `OMP_PARALLEL`. It deliberately avoids setting `OMP_PARALLEL_COMBINED` for plain `parallel masked`, because masked is not represented as a gimplification OpenMP context and setting the flag could confuse it with `parallel masked taskloop simd`.

The central dispatcher `gfc_trans_omp_directive` maps `code->op` to the correct helper. Many non-combined constructs are delegated to helpers defined outside this chunk, including `gfc_trans_omp_allocators`, `gfc_trans_omp_assume`, `gfc_trans_omp_atomic`, `gfc_trans_omp_cancel`, `gfc_trans_omp_critical`, `gfc_trans_omp_do`, `gfc_trans_omp_dispatch`, `gfc_trans_omp_error`, `gfc_trans_omp_flush`, `gfc_trans_omp_masked`, `gfc_trans_omp_master`, `gfc_trans_omp_ordered`, and `gfc_trans_omp_parallel`.

## Workshare Translation

`gfc_trans_omp_workshare` is a statement-by-statement translator for Fortran workshare. It:

- Starts at `code->block->next` and pushes a binding level.
- Sets global `ompws_flags` to `OMPWS_WORKSHARE_FLAG`.
- Translates each supported child statement opcode using the relevant Fortran translator.
- Sets `OMPWS_NOWAIT` on the last statement when the workshare clause has `nowait`.
- Treats every statement as a single unit by default via `OMPWS_CURR_SINGLEUNIT`; scalarizer-related flags can be cleared or set by nested translation.
- Groups adjacent single-unit statements into a shared `singleblock`, emitted as one `OMP_SINGLE`.
- Emits non-singleunit translated statements directly into the workshare block.
- Wraps the last single block in `OMP_SINGLE` with an explicit `OMP_CLAUSE_NOWAIT` when needed.
- Emits an OpenMP barrier when the resulting workshare body is empty and `nowait` is absent.
- Resets `ompws_flags` to zero before returning.

Supported child statements are assignments, pointer/init assignments, `forall`, `where`, OpenMP atomic, selected nested OpenMP constructs, and block constructs. Unsupported opcodes trigger `gfc_internal_error`.

## OpenACC Dispatch

`gfc_trans_oacc_declare` translates OpenACC declare as an `OACC_DATA` tree using `code->ext.oacc_declare->clauses` and the nested body.

`gfc_trans_oacc_directive` dispatches OpenACC opcodes:

- Combined parallel/kernels/serial loop constructs go to `gfc_trans_oacc_combined_directive`.
- Non-loop parallel/kernels/serial/data/host_data constructs go to `gfc_trans_oacc_construct`.
- `EXEC_OACC_LOOP` reuses `gfc_trans_omp_do`.
- Update/cache/enter/exit data go to `gfc_trans_oacc_executable_directive`.
- Wait goes to `gfc_trans_oacc_wait_directive`.
- Atomic reuses `gfc_trans_omp_atomic`.
- Declare goes to `gfc_trans_oacc_declare`.

This shows the file's shared lowering model: OpenACC loop/atomic lowering reuses OpenMP-oriented helpers where the GENERIC representation or clause translation is shared.

## Declare SIMD, Context Selectors, Declare Variant, And Metadirective

`gfc_trans_omp_declare_simd` skips namespaces with entries, translates each `gfc_omp_declare_simd` clause list in "declare simd" mode, wraps non-null clauses in a tree list, and prepends an `"omp declare simd"` attribute to the procedure backend declaration.

`gfc_trans_omp_set_selector` lowers parsed OpenMP trait selector sets:

- Invalid selectors are preserved with `OMP_TRAIT_INVALID` so selector matching can fail later rather than silently ignoring them.
- Expression properties are converted through `gfc_conv_expr`.
- Identifier properties become `get_identifier` nodes.
- Name-list properties become `OMP_TP_NAMELIST_NODE` properties with either identifiers or constant trees.
- Clause-list properties are lowered through `gfc_trans_omp_clauses` in declare/trait context.
- Selector scores are converted with `gfc_conv_expr`.
- The result is built through `make_trait_property`, `make_trait_selector`, and `make_trait_set_selector`.

`gfc_trans_omp_declare_variant` is a large validator and attribute builder for `declare variant`:

- It walks the current namespace and parent namespaces when the current namespace is a formal interface namespace.
- It validates the optional base procedure name, rejects entry/generic/procedure-pointer/implicit-interface base procedures, and marks directives as checked or erroneous.
- It ignores directives that do not apply to the current procedure.
- It resolves the variant symbol, including a fallback `gfc_find_sym_tree` lookup for implicit or missing symbols.
- It lowers and checks context selectors via `omp_check_context_selector(... OMP_CTX_DECLARE_VARIANT)`.
- It rejects invalid variant symbols, variants that equal the base function, and non-SIMD variants with incompatible interfaces.
- For `append_args`, it temporarily detaches extra dummy arguments from the variant formal list before interface comparison, then restores the list and validates the extra arguments as scalar nonpointer nonallocatable integer dummies of `omp_interop_kind`, not `OPTIONAL`.
- It requires `adjust_args` or `append_args` to be paired with the `dispatch` construct selector.
- For valid variants, it marks the variant symbol referenced, calls `omp_mark_declare_variant`, and when the selector matches the current compilation context attaches an `"omp declare variant base"` attribute to the base function.
- It builds variant argument metadata for `need_device_ptr`, currently unsupported `need_device_addr`, and `append_args`, then attaches it as `"omp declare variant variant args"` to the variant declaration.

`gfc_trans_omp_metadirective` lowers metadirective variants:

- It creates an `OMP_METADIRECTIVE` node.
- For each parsed variant, it lowers/checks selectors in `OMP_CTX_METADIRECTIVE` mode.
- Nonmatching variants are skipped immediately.
- For matching variants, it translates the following body once if present, temporarily detaches `variant->code->next` so only the variant directive itself is translated, restores the link, and appends a `make_omp_metadirective_variant(ctx, directive, body)` node.
- It leaves a TODO to resolve metadirectives earlier when possible.

## Allocation Tracking Helpers

`gfc_omp_call_add_alloc` and `gfc_omp_call_is_alloc` lazily build declarations for libgomp helper functions:

- `GOMP_add_alloc(void *) -> void` records a pointer as allocated by `GOMP_alloc`.
- `GOMP_is_alloc(void *) -> bool` tests and removes tracking before `GOMP_free` or `omp_realloc`.

Both cache the generated function declaration in a static local `tree fn`, assign an `fn spec` type attribute string, and return a one-argument call expression at `input_location`.

## State And Invariants

Important state manipulated in this chunk:

- `clausesa[GFC_OMP_SPLIT_NUM]` arrays contain per-component `gfc_omp_clauses` views of a combined directive. Ownership is mixed: most fields are shallow copies of lists/expressions from `code->ext.omp_clauses`; generated implicit clauses and allocate lists are allocated and later freed by `gfc_free_split_omp_clauses`.
- `mask`, `innermost`, and `is_loop` in `gfc_split_omp_clauses` encode the semantic shape of a combined construct. Many later clause placement decisions depend on these values.
- `stmtblock_t` values accumulate side-effecting expression trees and declaration scopes. `pushlevel`/`poplevel` must stay balanced around nested directive bodies.
- `flag_openmp` controls whether actual OpenMP tree nodes/clauses are built in several helpers. Some helpers still translate bodies when OpenMP lowering is disabled.
- Combined marker bits such as `OMP_PARALLEL_COMBINED`, `OMP_TEAMS_COMBINED`, `OMP_TARGET_COMBINED`, and `OMP_MASKED_COMBINED` are semantic state consumed by later gimplification.
- `cfun->has_omp_target` is set for generated `OMP_TARGET` nodes.
- Global `ompws_flags` coordinates workshare lowering with nested scalarizer/translation code.
- `input_location` is updated in workshare translation and is used by taskwait/taskyield/libgomp-call builders and several tree builders.
- `odv->checked_p` and `odv->error_p` memoize declare-variant validation status across namespace scans.
- `variant_proc_sym->formal` may be temporarily modified during `append_args` validation and must be restored.
- `DECL_ATTRIBUTES` on base and variant function declarations are extended with OpenMP attributes.
- `gfc_omp_namelist` expressions for `adjust_args` may have their `mpz_t` integer values mutated when relative forms using `omp_num_args` are normalized.

Key invariants:

- Every split clause array allocated inside a helper must be released exactly once through `gfc_free_split_omp_clauses`.
- Every `pushlevel` on paths that build scoped bodies must have a corresponding `poplevel`, and the chosen `BIND_EXPR` form must match whether the translated body already is a `BIND_EXPR`.
- Combined directive helpers must pass the right split bucket to inner helpers; clause placement errors here produce valid-looking trees with wrong OpenMP semantics.
- The `allocate` clause distribution assumes `tails[i]` is initialized before use by checking whether `clausesa[i].lists[OMP_LIST_ALLOCATE]` is null.
- Workshare relies on nested translators maintaining `ompws_flags` correctly; incorrect flag preservation can wrap workshared code in `OMP_SINGLE` or omit required synchronization.
- `declare variant` attribute metadata uses exact argument indexes including hidden return-by-reference and character-length offsets.

## Dependencies

This chunk depends heavily on declarations and helpers outside the requested range:

- Data structures and enums: `gfc_code`, `gfc_omp_clauses`, `gfc_omp_namelist`, `gfc_namespace`, `gfc_symbol`, `gfc_symtree`, `gfc_omp_declare_simd`, `gfc_omp_declare_variant`, `gfc_omp_set_selector`, `gfc_omp_selector`, `gfc_omp_trait_property`, `gfc_omp_variant`, `gfc_exec_op`, `omp_clause_code`, `omp_tss_code`, `omp_ts_code`, and `tree`.
- Split constants and masks: `GFC_OMP_SPLIT_*`, `GFC_OMP_MASK_*`, `OMP_LIST_*`, `OMP_IF_*`, `OMP_DEFAULTMAP_CAT_NUM`, and workshare flags `OMPWS_*`.
- OpenMP/OpenACC translation helpers defined elsewhere in this file: `gfc_trans_omp_do`, `gfc_trans_omp_clauses`, `gfc_trans_omp_code`, `gfc_trans_omp_parallel`, `gfc_trans_omp_masked`, `gfc_trans_omp_master`, `gfc_trans_omp_atomic`, `gfc_trans_omp_barrier`, `gfc_trans_omp_cancel`, `gfc_trans_omp_cancellation_point`, `gfc_trans_omp_critical`, `gfc_trans_omp_depobj`, `gfc_trans_omp_dispatch`, `gfc_trans_omp_error`, `gfc_trans_omp_flush`, `gfc_trans_omp_ordered`, `gfc_trans_omp_allocators`, `gfc_trans_omp_assume`, and OpenACC helpers.
- Clause-management helpers: `gfc_add_firstprivate_if_unmapped`, `gfc_add_clause_implicitly`, `gfc_free_split_omp_clauses`, and `gfc_get_omp_namelist`.
- Fortran lowering helpers: `gfc_trans_code`, `gfc_trans_assign`, `gfc_trans_pointer_assign`, `gfc_trans_init_assign`, `gfc_trans_forall`, `gfc_trans_where`, `gfc_trans_block_construct`, `gfc_trans_label_here`, `gfc_conv_expr`, `gfc_conv_constant_to_tree`, and symbol/interface helpers.
- GCC tree APIs and macros: `make_node`, `build1_loc`, `build2_loc`, `build3_v`, `build_call_expr_loc`, `build_tree_list`, `tree_cons`, `chainon`, `SET_EXPR_LOCATION`, `TREE_TYPE`, `TREE_CODE`, `DECL_ATTRIBUTES`, and `OMP_*` accessors.
- Middle-end OpenMP APIs: `make_trait_property`, `make_trait_selector`, `make_trait_set_selector`, `omp_check_context_selector`, `omp_get_context_selector`, `omp_get_context_selector_list`, `omp_context_selector_matches`, `omp_mark_declare_variant`, and `make_omp_metadirective_variant`.
- Diagnostics and locations: `gfc_error`, `gfc_warning`, `inform`, `sorry_at`, `gfc_get_location`, `gfc_get_location_range`, `input_location`, and `OPT_Wopenmp`.
- GMP integer helpers are used for `adjust_args` index normalization.
- Libgomp builtins and declarations: `BUILT_IN_GOMP_TASKWAIT`, `BUILT_IN_GOMP_TASKYIELD`, `build_fn_decl`, and generated `GOMP_add_alloc`/`GOMP_is_alloc`.

## Risks And Edge Cases

- The chunk starts in the middle of `gfc_split_omp_clauses`, so the initial zeroing of `clausesa`, declarations of local variables, and earlier opcode mappings are not visible here. Reviewing only this chunk can miss setup assumptions.
- There appears to be a suspicious comparison at lines 8542 and 8546: `innermost != GFC_OMP_MASK_PARALLEL` and `innermost != GFC_OMP_MASK_TEAMS` compare a split enum value against mask constants. If the constants do not intentionally share values, this condition may not express the intended "innermost split is not parallel/teams" check. This requires cross-chunk/type-definition confirmation.
- Clause splitting is shallow-copy heavy. Any helper that mutates clause lists must know whether it owns nodes or is aliasing the original `code->ext.omp_clauses`.
- `allocate` clause distribution appends newly allocated list nodes to split buckets for every privatization match. A symbol in multiple privatization lists for the same split bucket can produce multiple allocate entries unless earlier semantic checks prevent it.
- Several helpers call `poplevel` after delegating to inner helpers that may or may not have pushed a level, relying on the established calling pattern of `gfc_trans_omp_do` and related helpers. Incorrect `pblock` choices can unbalance scopes.
- `gfc_trans_omp_parallel_do` uses a schedule/ordered heuristic to decide whether to push a binding level when called top-level. This is tightly coupled to `gfc_trans_omp_do` body generation.
- `gfc_trans_omp_target` temporarily moves `num_teams` and `thread_limit` fields out of the teams split bucket to force pre-target evaluation. This mutates the split array and depends on no later code needing those fields in the teams bucket.
- `gfc_trans_omp_master_masked_taskloop` intentionally avoids splitting clauses for some master forms. Paths for `EXEC_OMP_MASTER_TASKLOOP_SIMD` and `EXEC_OMP_MASTER_TASKLOOP` rely on original clauses being acceptable for the delegated helper.
- `gfc_trans_omp_parallel_master_masked` does not set `OMP_PARALLEL_COMBINED` for plain `parallel masked`. This is deliberate; changing it can cause gimplification to confuse two distinct nesting structures.
- `gfc_trans_omp_workshare` supports a limited opcode set and emits an internal error for unexpected statements. Front-end semantic filtering must ensure unsupported constructs do not reach it.
- `gfc_trans_omp_workshare` updates `input_location` per child statement and later uses it for a generated `nowait` clause; stale or surprising locations can affect diagnostics/source maps.
- `declare variant` `append_args` validation temporarily edits `variant_proc_sym->formal`. Any early exit added in this region must restore the formal list.
- `adjust_args` normalization mutates parsed integer expression values with `mpz_add_ui`/`mpz_ui_sub`. Reusing the same parse node later could observe normalized rather than original values.
- `need_device_addr` is explicitly not implemented and emits a one-time `sorry_at`, leaving `need_device_addr_list` effectively unused after that path.
- `gfc_trans_omp_metadirective` translates `next_code` only once and reuses the resulting `tree_body` for all matching variants with following code. This avoids duplicate lowering but assumes the shared body tree is safe to reuse across variants.
- Many `gcc_unreachable` defaults rely on parser/semantic phases to filter invalid opcode/helper combinations before translation.

## Unresolved Cross-Chunk References

- The beginning of `gfc_split_omp_clauses`, including local declarations, initial `memset`/initialization, earlier opcode cases, and definitions of `mask`, `innermost`, and `is_loop`, is before line 8132.
- Definitions of `GFC_OMP_SPLIT_*` and `GFC_OMP_MASK_*` are outside this chunk; they are needed to confirm the apparent split-vs-mask comparisons in the implicit-clause propagation checks.
- Implementations of `gfc_trans_omp_do`, `gfc_trans_omp_clauses`, `gfc_free_split_omp_clauses`, `gfc_add_clause_implicitly`, and `gfc_add_firstprivate_if_unmapped` are outside this range but are central to correctness of clause ownership, implicit propagation, and scope behavior.
- The semantic validation that decides which clause lists can appear on which directive is outside this chunk; this code assumes the parsed `gfc_omp_clauses` is already mostly valid.
- OpenACC construct translators called from `gfc_trans_oacc_directive` are outside this range.
- The middle-end representation and gimplification behavior for `OMP_*_COMBINED` flags is outside this file.
- Consumers of `"omp declare simd"`, `"omp declare variant base"`, and `"omp declare variant variant args"` attributes live outside this chunk.
- `gfc_trans_omp_metadirective` leaves early metadirective resolution as a TODO, so final selection/lowering behavior depends on later middle-end OpenMP handling.


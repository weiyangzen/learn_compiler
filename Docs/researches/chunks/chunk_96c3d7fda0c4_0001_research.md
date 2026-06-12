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

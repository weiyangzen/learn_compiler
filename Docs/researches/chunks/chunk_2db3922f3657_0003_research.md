# Chunk Research: chunk_2db3922f3657_0003

Source path: `sources/gcc/gcc/c/c-typeck.cc`  
Line range: 16417-19045

## Scope

This chunk starts at the final map-expansion branch of `handle_omp_array_sections`, then contains the C front end's OpenMP/OpenACC clause finalization path and several exported helper APIs near the end of `c-typeck.cc`.

The dominant body is `c_finish_omp_clauses`, which validates, canonicalizes, expands, and removes invalid `OMP_CLAUSE_*` nodes for OpenMP and OpenACC constructs. The rest of the chunk exposes mapper-clause finishing, OpenMP atomic copy construction, transaction statement construction, qualified-type construction, `va_arg` expression building, structural tree comparison, and implicit-function-declaration querying.

## APIs And Entry Points

- Tail of `handle_omp_array_sections(tree &c, enum c_omp_region_type ort)` at lines 16417-16438: after expanding a map clause through `c_omp_address_inspector::expand_map_clause`, it marks maybe-zero-length array sections and can replace the current clause node with the expanded node when duplicate detection would be unreliable for chained base-decl access.
- `c_clone_omp_udr(tree stmt, tree omp_decl1, tree omp_decl2, tree decl, tree placeholder)` clones a user-defined reduction body using `copy_body_data`, remapping OpenMP internal variables to the concrete declaration and placeholder.
- `c_find_omp_placeholder_r` and `c_find_omp_var_r` are `walk_tree` callbacks used to find placeholders or iterator-variable references inside expressions, types, aggregate fields, field offsets, and integral type bounds.
- `c_omp_finish_iterators(tree iter)` validates and folds OpenMP iterator vectors, stores folded begin/end/step/original-step expressions back into the iterator records, and returns whether clauses using the iterators should be removed.
- `c_oacc_check_attachments(tree c)` validates OpenACC `attach` and `detach` map clauses by stripping `OMP_ARRAY_SECTION` wrappers and requiring a pointer-typed base expression.
- `c_finish_omp_clauses(tree clauses, enum c_omp_region_type ort)` is the main public clause finalizer declared in `c-tree.h` and called from `c-parser.cc` for many OpenMP/OpenACC constructs.
- `c_omp_finish_mapper_clauses(tree clauses)` is the language hook target for mapper-instantiated clauses; it delegates to `c_finish_omp_clauses(clauses, C_ORT_OMP)`.
- `c_omp_clause_copy_ctor(tree clause, tree dst, tree src)` is used by OpenMP clause copy/assignment hooks. For ordinary C objects it emits `dst = src`; for `_Atomic` lvalues it emits a sequentially consistent `__atomic_load` into a temporary followed by `__atomic_store` to the destination.
- `c_finish_transaction(location_t loc, tree block, int flags)` creates a `TRANSACTION_EXPR`, applies outer/relaxed transaction flags, and adds it to the statement stream.
- `c_build_qualified_type(tree type, int type_quals, tree orig_qual_type, size_t orig_qual_indirect)` builds qualified C types, with special recursive handling for array element qualification and optional preservation of typedef-derived qualified array nodes.
- `c_build_va_arg(location_t loc1, tree expr, location_t loc2, tree type, tree type_expr)` validates and builds a `va_arg` expression for the parser.
- `c_tree_equal(tree t1, tree t2)` recursively compares two GCC `tree` nodes for structural equality under C front-end rules.
- `c_decl_implicit(const_tree fndecl)` returns `C_DECL_IMPLICIT(fndecl)`.

## Control Flow

`c_finish_omp_clauses` first removes duplicate maps for non-OpenACC regions, initializes several temporary bitmaps, scans OpenACC clauses to remember whether `async` appears, then walks the clause chain by pointer-to-link so invalid clauses can be spliced out in place. Clause expansion groups are tracked with `grp_start_p` and `grp_sentinel`; if one expanded node in a group is invalid, the whole group is removed to avoid confusing later gimplification dependency resolution.

The first-pass switch performs clause-specific validation and normalization. Generic data-sharing clauses (`shared`, `private`, `firstprivate`, `lastprivate`, `linear`, reductions, `copyprivate`, `copyin`, `uniform`, device pointer/address clauses, and inclusive/exclusive scan clauses) eventually flow through duplicate-variable checks using `generic_head`, `firstprivate_head`, `lastprivate_head`, `map_head`, `map_field_head`, `map_firstprivate_head`, `oacc_reduction_head`, and `is_on_device_head`. Some cases set `need_complete` and `need_implicitly_determined`, causing a common post-switch check for complete type, predetermined sharing, threadprivate status, and illegal const qualification.

Reduction clauses do the heaviest transformation. Array sections are normalized by `handle_omp_array_sections`, `inscan` reductions reject array sections, complete types are required, OpenACC async reductions mark declarations addressable, array objects are converted to `MEM_REF` views over computed index types, `_Atomic` element types are rejected, task reductions reject zero-sized and variable-sized element types, and built-in reductions reject invalid floating/complex operator combinations. User-defined reductions clone merge and initializer bodies with `c_clone_omp_udr`, create artificial placeholders, preserve addressability needs, wrap cloned statements in `BIND_EXPR`, and set `OMP_CLAUSE_REDUCTION_OMP_ORIG_REF` when the initializer still references the placeholder.

Linear clauses validate integral or pointer variables, reject `_Atomic`, enforce OpenMP declare-simd variable-stride restrictions, convert parameter steps to later `uniform` checks, and canonicalize pointer strides by computing the byte-distance of `ptr + step` from `ptr`. Duplicate validation for `declare simd` reuses `map_head` as the uniform-parameter bitmap.

Implicit `firstprivate` and implicit `map` clauses are moved to the end of the clause list once, preserving explicit clauses ahead of implicit ones. This reorder path builds two temporary chains for implicit maps and firstprivates, removes them from the current list, and appends them after the remaining clauses.

`depend` and `affinity` clauses process optional iterator declarations. Iterators are finalized once per iterator list and reused through `last_iterators`; failures turn the dependent expression into `error_mark_node`. Array sections are handled specially, `depend(depobj: ...)` rejects array sections, `omp_all_memory` is allowed only for `out` or `inout`, lvalues and non-bit-fields are required, `omp_depend_t` is required only for `depobj`, and successful expressions are converted through address-taking and indirect-reference rebuilding.

Map, `to`, `from`, and cache clauses parse address tokens with `omp_addr_tokenizer`, validate OpenACC attachment pointer requirements, use `c_omp_address_inspector` to check and expand supported map expressions, reject threadprivate or non-mappable bases, mark variables addressable except for firstprivate pointer maps, and manage duplicate base/field tracking. Array sections are expanded through `handle_omp_array_sections`, and non-array map clauses can be expanded into grouped map nodes by `ai.expand_map_clause`. Attach/detach clauses with no explicit size have `OMP_CLAUSE_SIZE` reset or set to zero because the size slot represents a bias for those map kinds.

Specialized clauses then update local state for deferred cross-clause checks. The function records `nowait`, `order`, `ordered`, `schedule`, `safelen`, `simdlen`, `grainsize`, `num_tasks`, `mergeable`, `nogroup`, `full`, `partial`, `detach`, and interop action/depend clauses. Some conflicts are diagnosed immediately, such as `copyprivate` with a previously seen `nowait`, `order` with an already seen `ordered`, duplicate `detach`, and `inbranch` with `notinbranch`.

After the main walk, `c_finish_omp_clauses` performs global checks and cleanup passes. It propagates iterator lists across any remaining expanded group, clamps `simdlen` down to `safelen` after diagnosing the mismatch, removes the `nonmonotonic` schedule modifier when combined with `ordered`, rejects `ordered` or `schedule` with `inscan reduction`, validates declare-simd variable steps against `uniform`, clears `inscan` markers after mixed reductions, marks maps that correspond to `target in_reduction`, validates `allocate` clauses against explicit privatization clauses, and diagnoses pairwise conflicts such as `nogroup` with reductions, `grainsize` with `num_tasks`, `full` with `partial`, `detach` with `mergeable`, detach event handles in data-sharing clauses, and interop `depend` without target-sync action clauses. It releases the bitmap obstack and returns the possibly shortened clause chain.

`c_omp_finish_iterators` is a nested-loop validator. For each iterator it rejects invalid, non-integral/non-pointer, `_Atomic`, const, missing, zero, or non-integral step forms. It casts begin/end to the iterator type, saves the original folded step, casts the operational step, converts pointer steps into signed byte distances, then walks all later iterators to reject references to the current outer iterator in their type, begin, end, or step expressions.

`c_build_qualified_type` handles arrays before scalar/object types. For arrays it recursively qualifies the element type, tries to reuse an existing variant with matching stripped-array qualifiers, name, context, and attributes, or builds a variant copy that preserves address space, reverse-storage-order canonical handling, and structural-equality requirements. For non-arrays it rejects invalid `restrict`, delegates to `build_qualified_type` unless an original qualified type is being preserved, asserts variable-size flags remain consistent, and clears incomplete-var lists on non-main record/union/enum variants.

`c_tree_equal` strips leading `NON_LVALUE_EXPR`, checks code and constant type compatibility, then handles specific tree codes before falling back to class-based operand recursion. Constants compare by value, constructors compare element-by-element, calls compare callee and arguments, target expressions treat unallocated anonymous temporaries as wildcards, component refs require the same field declaration, declaration and identifier nodes only match by pointer identity already handled at the top, conversions require compatible result types, expression classes compare selected operands, and type nodes use `comptypes`.

## State And Ownership

- `c_finish_omp_clauses` owns only transient validation state. It mutates the incoming clause chain in place by rewriting `OMP_CLAUSE_CHAIN` links, clause declarations, sizes, iterator fields, map/reduction flags, and schedule/reduction modifiers.
- The duplicate-detection bitmaps are keyed by `DECL_UID`. Their meanings are context-dependent: `map_head` also acts as `uniform_head` for `C_ORT_OMP_DECLARE_SIMD`, and `oacc_reduction_head` is also reused for nontemporal or target in-reduction tracking depending on region type.
- `grp_start_p` and `grp_sentinel` model ownership of expanded map-clause groups. A removal inside an expanded group rewrites the original group start to the sentinel, effectively dropping every generated node in that group.
- `last_iterators` and `last_iterators_remove` cache iterator validation across adjacent clauses sharing the same iterator list, avoiding repeated folding and diagnostics.
- User-defined reduction finalization replaces `OMP_CLAUSE_REDUCTION_PLACEHOLDER` from the parser-provided `TREE_VEC` description with a new artificial `VAR_DECL` placeholder and fills `OMP_CLAUSE_REDUCTION_MERGE`, `OMP_CLAUSE_REDUCTION_INIT`, optional `OMP_CLAUSE_REDUCTION_DECL_PLACEHOLDER`, and addressability flags.
- `c_omp_clause_copy_ctor` creates a temporary variable for atomic copies and suppresses warnings on that temporary. It constructs builtin call parameter vectors locally and returns an expression tree; it does not itself emit statements.
- `c_build_qualified_type` can create new type variants and canonical types, and it preserves or clears type metadata such as `TYPE_ADDR_SPACE`, `TYPE_CANONICAL`, `TYPE_REVERSE_STORAGE_ORDER`, and `C_TYPE_INCOMPLETE_VARS`.
- `c_build_va_arg` may force evaluation of the `va_list` expression and then a trap for array types under C99, returning a compound expression whose final value is a compound literal of the requested array type.

## Dependencies

- This chunk depends on the GCC tree representation and front-end macros: `tree`, `TREE_CODE`, `TREE_TYPE`, `OMP_CLAUSE_*` accessors, `TYPE_*` accessors, `DECL_*` accessors, `VAR_P`, `PARM_DECL`, `MEM_REF`, `OMP_ARRAY_SECTION`, and the tree-code class system.
- OpenMP/OpenACC validation depends on helpers and constants defined elsewhere in GCC: `omp_remove_duplicate_maps`, `handle_omp_array_sections_1`, `omp_parse_expr`, `omp_access_chain_p`, `c_omp_address_inspector`, `omp_mappable_type`, `c_omp_predetermined_sharing`, `c_omp_predefined_variable`, `c_omp_depend_t_p`, `c_omp_interop_t_p`, `user_omp_clause_code_name`, `omp_clause_code_name`, and the `GOMP_MAP_*` and `C_ORT_*` enums.
- Clause expression normalization uses C front-end builders and folders: `require_complete_type`, `build_c_cast`, `c_fully_fold`, `save_expr`, `pointer_int_sum`, `fold_build2_loc`, `fold_convert`, `build_fold_addr_expr`, `build_unary_op`, `build_indirect_ref`, `c_build_array_type`, and `c_build_pointer_type`.
- User-defined reduction cloning depends on middle-end inline-copy utilities: `copy_body_data`, `hash_map<tree, tree>`, `copy_tree_body_r`, `copy_decl_no_change`, `CB_CGE_DUPLICATE`, `DECL_STRUCT_FUNCTION`, and `current_function_decl`.
- Atomic copy construction depends on generic atomics builtins and call construction: `really_atomic_lvalue`, `create_tmp_var`, `builtin_decl_explicit`, `BUILT_IN_ATOMIC_LOAD`, `BUILT_IN_ATOMIC_STORE`, `MEMMODEL_SEQ_CST`, and `c_build_function_call_vec`.
- Public declarations and hooks are outside this chunk: `c-tree.h` declares several APIs, and `c-objc-common.h` maps OpenMP language hooks to `c_omp_clause_copy_ctor` and `c_omp_finish_mapper_clauses`.
- Parser callers in `c-parser.cc` feed `c_finish_omp_clauses` for OpenMP/OpenACC region kinds, `c_build_va_arg` for `va_arg`, and `c_tree_equal` for OpenMP atomic parsing.

## Risks And Edge Cases

- The chunk begins in the middle of `handle_omp_array_sections`; the local tail shows map expansion and duplicate-detection bypass behavior, but the full size/contiguity computation is in the previous chunk.
- `c_finish_omp_clauses` is a very broad switch with context-sensitive bitmap reuse. A change to one clause class can accidentally affect another region mode, especially where `map_head`, `aligned_head`, and `oacc_reduction_head` have alternate meanings.
- Clause removal during grouped map expansion is intentionally coarse. It avoids later gimplifier confusion, but a single diagnostic in one generated clause silently drops all nodes in that expansion group.
- Duplicate detection is explicitly skipped or weakened for chained base-decl access in some map expressions because duplicate detection is known not to work properly there. That creates a visible correctness gap for complex map expressions.
- OpenACC and OpenMP duplicate semantics diverge in several branches. The same declaration can be accepted, rejected, or silently removed depending on `ort`, `openacc`, implicit-map status, and whether the declaration is tracked as a whole object or field base.
- `c_omp_finish_iterators` uses `orig_qual_indirect - 1` style recursion indirectly through array qualification elsewhere and assumes iterator vector slots have expected shapes. Badly formed parser input is mostly represented as `error_mark_node`, but malformed internal trees could still reach unchecked `TREE_VEC_ELT` access.
- Pointer iterator and pointer linear steps are converted to byte-distance expressions by constructing `ptr + step` and subtracting the original pointer as `sizetype`. This is front-end canonicalization rather than target execution, but it is sensitive to pointer arithmetic folding behavior.
- Reduction array handling rejects several zero-size cases, but some checks rely on `TYPE_SIZE_UNIT` being non-null and constant only after transformations. Variable-length reduction element types still fall into a `sorry` path for array `MEM_REF` reductions.
- User-defined reduction cloning mutates statement trees through `walk_tree` and wraps them in `BIND_EXPR`. Its correctness depends on the parser-provided `TREE_VEC` layout and on inline-copy machinery preserving the needed semantics while remapping only the two UDR declarations.
- `uses_allocators` validates allocator, memspace, and traits by checking enum/record type identifier strings such as `omp_allocator_handle_t`, `omp_memspace_handle_t`, and `omp_alloctrait_t`. This is direct and readable but depends on front-end type naming consistency.
- `c_build_qualified_type` decrements `orig_qual_indirect` when recursing through arrays. Callers must pass a sensible depth when `orig_qual_type` is relevant; otherwise unsigned underflow is possible in the parameter value, though the visible code only tests it against zero.
- `c_build_va_arg` intentionally creates a trap for C99 array `va_arg` use while still evaluating side effects. This unusual result tree can surprise later passes if they assume `va_arg` always lowers to `VA_ARG_EXPR`.
- `c_tree_equal` returns false for declarations and identifiers unless pointer equality was already true. That is appropriate for parser structural checks, but it is not alpha-equivalence and should not be reused for broader semantic identity comparisons.
- `c_tree_equal` calls `gcc_unreachable` for unsupported tree-code classes. New tree codes/classes added elsewhere must be audited before they can safely reach this helper.

## Unresolved Cross-Chunk References

- The body of `handle_omp_array_sections` and `handle_omp_array_sections_1` begins before line 16417; the current chunk only shows their final map-expansion behavior.
- `c_omp_address_inspector`, `omp_addr_tokenizer`, `omp_parse_expr`, and `omp_expand_map_clause`-related logic are defined earlier or elsewhere and are needed to fully explain supported map expression shapes.
- Parser construction of clause nodes, iterator vectors, UDR `TREE_VEC` layouts, mapper placeholders, and implicit clause ordering is outside this chunk, mostly in `c-parser.cc` and earlier OpenMP helpers.
- The full semantics of region flags such as `C_ORT_OMP`, `C_ORT_ACC`, `C_ORT_OMP_TARGET`, `C_ORT_OMP_DECLARE_SIMD`, `C_ORT_OMP_INTEROP`, and `C_ORT_OMP_EXIT_DATA` are declared outside this range.
- Gimplification consumers of the rewritten clause chain, especially `omp_resolve_clause_dependencies`, mapper instantiation in `gimplify.cc`, and later lowering of expanded map/reduction clauses, are outside this chunk.
- The language-hook declarations in `c-tree.h` and hook bindings in `c-objc-common.h` explain how `c_omp_finish_mapper_clauses` and `c_omp_clause_copy_ctor` are reached, but their surrounding hook dispatch is not in this chunk.
- Callers of `c_build_qualified_type` throughout `c-decl.cc`, `c-parser.cc`, and earlier parts of `c-typeck.cc` determine when `orig_qual_type` and `orig_qual_indirect` are meaningful.
- `c_tree_equal` is used by OpenMP atomic parsing in `c-parser.cc`; the parser-side invariants for which tree forms are compared are not visible here.

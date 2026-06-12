# Chunk Research: chunk_85ba96e0e180_0002

Source path: `sources/gcc/gcc/cp/semantics.cc`
Line range: 8541-14998

## Scope

This chunk starts in the middle of `finish_omp_clauses` and continues through the end of the file. It covers late OpenMP/OpenACC clause validation, OpenMP target implicit mapping for `this`, lambdas, members, and mappers, OpenMP construct builders, loop canonicalization, OpenMP atomic/runtime helper emission, transaction expression construction, constexpr string extraction for `static_assert`, `decltype` semantics, builtin layout/member/string helpers, type-trait expression/type folding, fold-expression builders, and a few C++ builtins.

The chunk ends at the generated GC include `gt-cp-semantics.h`. Definitions before line 8541 supply the start of `finish_omp_clauses`, helper labels such as `handle_field_decl`, and many local state bitmaps used by the first clause pass.

## APIs And Entry Points

- `finish_omp_clauses` tail: validates OpenMP/OpenACC clause operands for numeric expressions, map/motion clauses, `depend`, `detach`, `allocate`, `uses_allocators`, device-pointer clauses, order clauses, interop clauses, and performs a second pass for type completeness, copy/default constructor, copy assignment, destructor, predetermined sharing, and cross-clause conflicts.
- OpenMP privatization mapping helpers: `push_omp_privatization_clauses`, `pop_omp_privatization_clauses`, `save_omp_privatization_clauses`, and `restore_omp_privatization_clauses` manage non-static data-member remapping state around statement lists and lambdas.
- OpenMP directive builders: `finish_omp_threadprivate`, `begin_omp_structured_block`, `finish_omp_structured_block`, `begin_omp_parallel`, `finish_oacc_data`, `finish_oacc_host_data`, `finish_omp_construct`, `finish_omp_target`, `finish_omp_parallel`, `begin_omp_task`, and `finish_omp_task`.
- OpenMP target mapping helpers: `omp_target_walk_data`, `finish_omp_target_clauses_r`, and `finish_omp_target_clauses` walk target bodies and synthesize implicit mapper-binding and map clauses.
- OpenMP loop helpers: `handle_omp_for_class_iterator`, `finish_omp_for`, `finish_omp_for_block_walker`, and `finish_omp_for_block`.
- OpenMP atomic and runtime directives: `finish_omp_atomic`, `finish_omp_barrier`, `finish_omp_depobj`, `finish_omp_flush`, `finish_omp_taskwait`, `finish_omp_taskyield`, `finish_omp_cancel`, and `finish_omp_cancellation_point`.
- Transactional memory: `begin_transaction_stmt`, `finish_transaction_stmt`, and `build_transaction_expr`.
- Static assertion constexpr-message support: `cexpr_str::type_check`, `cexpr_str::extract` overloads, and `finish_static_assert`.
- C++ semantic type helpers: `finish_decltype_type`, `is_this_parameter`, `is_object_parameter`, and `apply_deduced_return_type`.
- Builtin and trait helpers: `classtype_has_nothrow_assign_or_copy_p`, `pointer_interconvertible_base_of_p`, `fold_builtin_is_pointer_inverconvertible_with_class`, `fold_builtin_is_corresponding_member`, `fold_builtin_is_string_literal`, `trait_expr_value`, `finish_structured_binding_size`, `finish_trait_expr`, and `finish_trait_type`.
- Fold/builtin finishers: `finish_left_unary_fold_expr`, `finish_right_unary_fold_expr`, `finish_binary_fold_expr`, `finish_builtin_launder`, `cp_build_vec_convert`, `cp_build_bit_cast`, and `cp_check_pragma_unroll`.
- Decimal pragma stubs: `set_float_const_decimal64`, `clear_float_const_decimal64`, and `float_const_decimal64_p`.

## OpenMP Clause Validation

The visible `finish_omp_clauses` section is a large switch over `OMP_CLAUSE_CODE`. It normalizes expression operands with `mark_rvalue_use`, `maybe_constant_value`, `maybe_convert_cond`, and `fold_build_cleanup_point_expr`, removes invalid clauses by relinking `OMP_CLAUSE_CHAIN`, and records seen variables in bitmaps such as `aligned_head`, `generic_head`, `map_head`, `map_field_head`, `map_firstprivate_head`, `firstprivate_head`, `lastprivate_head`, `oacc_reduction_head`, and `is_on_device_head`.

Numeric clause cases enforce integral type and range rules for `schedule`, `simdlen`, `safelen`, `async`, `wait`, `thread_limit`, `device`, `dist_schedule`, `grainsize`, `priority`, `hint`, `filter`, `tile`, `sizes`, and `partial`. Positive or non-negative constants are either diagnosed as errors or replaced with conservative defaults such as `integer_one_node` or `integer_zero_node`.

Data and mapping cases perform duplicate detection, threadprivate rejection, mappable-type checks, lvalue checks, bit-field rejection, and special OpenACC/OpenMP behavior. `OMP_CLAUSE_MAP`, `TO`, `FROM`, and `_CACHE_` use `omp_addr_tokenizer`, `cp_omp_address_inspector`, `handle_omp_array_sections`, and `cp_oacc_check_attachments` to parse and expand map expressions. Expanded clause groups are removed as a unit via `grp_start_p`/`grp_sentinel` if any member is invalid.

Special clause cases include allocator-type checks against `omp_allocator_handle_t`, `uses_allocators` validation of predefined allocators, memspace and trait arrays, `depend` support for iterators and `omp_all_memory`, `detach` enforcing a single `omp_event_handle_t`, interop action-clause checks for `omp_interop_t`, and conflict checks such as `inbranch` versus `notinbranch`, `order` versus `ordered`, `full` versus `partial`, `nowait` versus `copyprivate`, `detach` versus `mergeable`, `grainsize` versus `num_tasks`, and `nogroup` versus reduction.

The second pass classifies clauses by required semantic operations: complete type, default constructor, copy constructor, copy assignment, destructor, and implicitly determined sharing. It calls `finish_omp_reduction_clause`, `require_complete_type`, `complete_type_or_else`, `cxx_omp_predetermined_sharing_1`, `cxx_omp_create_clause_info`, and related helpers. It also patches `simdlen` against `safelen`, clears `inscan` reductions when incompatible with `ordered`/`schedule`, marks target maps that participate in reductions, and verifies `allocate` clauses refer to explicit privatization clauses.

## OpenMP Target Mapping Flow

`finish_omp_target_clauses_r` walks a target body without duplicates. It ignores unevaluated `sizeof`/`alignof` operands and existing `OMP_CLAUSE` nodes, records aggregate types with declared mappers, notes `this` usage, records pointer-typed non-static members, tracks lambda closure variables accessed through `DECL_VALUE_EXPR`, suppresses locals from lambda-object mapping, and records non-local lambda objects.

`finish_omp_target_clauses` initializes that walk from current function state. Non-static member functions derive a dummy current object; lambda functions derive `current_closure` from `DECL_ARGUMENTS`. In non-template code it also builds `_MAPPER_BINDING_` clauses for discovered mapper functions and nested mappers.

After the walk, it synthesizes leading map clauses in reverse insertion order. It may create a closure-object copy, map `*this`, attach or firstprivate-map the `this` pointer, rewrite user-specified `map(*this)` or `map(*ptr/ref)` pairs to target closure/member expressions, map captured pointer variables as zero-length array sections, map captured references as tofrom plus always-pointer, map pointer/reference-to-pointer members, and map accessed lambda objects plus their pointer/reference fields.

`finish_omp_target` calls this synthesis outside templates, builds an `OMP_TARGET` node, marks `OMP_TARGET_COMBINED`, and then restricts map kinds to target-legal `to`, `from`, `tofrom`, `alloc`, firstprivate pointer/reference, pointer/attach variants, and present/always forms.

## OpenMP Loop And Runtime Flow

`handle_omp_for_class_iterator` lowers a class random-access iterator loop into an integral temporary loop. It validates the controlling predicate, computes `end - iter`, checks loop-IV use, canonicalizes increment expressions, creates temporaries for the synthetic IV and last value, rewrites pre-body/body to update the original iterator from the synthetic IV, and attaches lastprivate statements for iterator restoration.

`finish_omp_for` validates vectorized loop components for collapse/tile/sizes/ordered nests, extracts declarations from initializer expressions, preserves source locations, defers dependent loops as raw `OMP_FOR` nodes, handles class iterators, canonicalizes integral/pointer initializers, calls `c_finish_omp_for`, performs loop-IV checks, wraps cleanup points around side-effecting bounds/increments, fills missing SIMD linear steps, and adjusts `OMP_LOOP` lastprivate loop-IV clause info.

`finish_omp_for_block` repairs scoping for declarations introduced inside range-for lowering by moving selected variables from existing `BIND_EXPR` variable lists into a new `BIND_EXPR` around the `OMP_FOR` body.

`finish_omp_atomic` validates memory-expression identity for update/capture forms, delegates non-dependent lowering to `c_finish_omp_atomic`, and builds template-preserving `OMP_ATOMIC` trees when dependent. The barrier, flush, taskwait, taskyield, cancel, and cancellation-point helpers emit calls to GOMP/sync builtins using `finish_call_expr` and `finish_expr_stmt`; cancel helpers derive the construct mask from clauses and validate `if(cancel:)`.

## C++ Semantic Utilities

The transaction helpers build and finish `TRANSACTION_EXPR` nodes, gated by `flag_tm`, with relaxed/outer flags and optional `MUST_NOT_THROW_EXPR` wrapping.

`cexpr_str` accepts either a literal string or an object with `size()` and `data()` members. It validates conversions to `std::size_t` and `const char*` or `const char8_t*`, evaluates in normal or constexpr-context mode, extracts bytes from literals or array constructors, handles offsets, reports non-constant data, and translates execution/UTF-8 string bytes to the source charset.

`finish_static_assert` defers instantiation-dependent assertions, handles `consteval` blocks by evaluating once, contextually converts the condition to bool, folds it in manifestly constant-evaluated mode, extracts and reports constexpr messages on failure, diagnoses the failing logical clause, and suppresses `-Wreturn-type` after failed assertions in functions.

`finish_decltype_type` implements `decltype` in an unevaluated context. It rejects type arguments, preserves dependent forms as `DECLTYPE_TYPE`, instantiates non-dependent template expressions, resolves overloads and non-static member functions, implements id-expression/member-access rules including decomposition declarations, capture proxies, bit-fields, NTTP objects, and contract const wrappers, and implements non-id expression lvalue/xvalue reference rules with special lambda capture handling.

`apply_deduced_return_type` updates an auto function's return type, conversion-function name, postconditions, result declaration, result qualifiers, and cached aggregate-return flags in `DECL_STRUCT_FUNCTION`.

## Builtins And Type Traits

The pointer/member builtins implement C++ layout predicates. `pointer_interconvertible_base_of_p` requires non-union class types, standard-layout derived types, and unique derivation unless the types are the same. `fold_builtin_is_pointer_inverconvertible_with_class` checks a pointer-to-data-member argument, verifies the first non-static data-member rule, expands pointer-member constants, and folds offset-zero tests. `fold_builtin_is_corresponding_member` checks two pointer-to-data-member operands, complete standard-layout class bases, layout-compatible member types, common-initial-sequence recursion, anonymous aggregate handling, and emits runtime equality/range tests when offsets are not compile-time constants. `fold_builtin_is_string_literal` recognizes pointers to const character types ultimately addressing `STRING_CST`.

`trait_expr_value` centralizes boolean type-trait evaluation for trivial/nothrow operations, constructibility/assignability/destructibility, class layout properties, member/pointer/reference/object classification, invocability, base relationships, layout compatibility, structural type, temporary reference predicates, and template-argument deducibility. It delegates to helpers such as `is_xible`, `is_nothrow_xible`, `is_trivially_xible`, `is_convertible`, `build_invoke`, `expr_noexcept_p`, `layout_compatible_type_p`, and `type_targs_deducible_from`.

`check_trait_type` applies completeness rules that differ by trait family, including special handling for arrays of unknown bound, void, non-class types, and class-only checks. `same_type_ref_bind_p` avoids unnecessary completeness checks for direct same-type reference binding. `finish_trait_expr` creates dependent `TRAIT_EXPR` nodes in templates, handles rank/type-order/structured-binding-size directly, performs completeness validation, and otherwise wraps the boolean result with source location. `finish_trait_type` handles type-yielding traits such as add/remove reference, pointer, cv, extents, decay, type-pack element, and underlying type, or builds dependent `TRAIT_TYPE`.

## Fold Expressions And Builtins

The fold helpers build dependent unary and binary fold-expression trees. They require exactly one pack side for binary folds, wrap pack operands with `make_pack_expansion`, encode the operator as an integer node, preserve assignment-style operator state in `FOLD_EXPR_MODIFY_P`, and assign a dependent operator type.

`finish_builtin_launder` decays non-dependent arguments, enforces pointer-to-object type, preserves original arguments for templates, and emits an `IFN_LAUNDER` internal call. `cp_build_vec_convert` validates vector conversion via `c_build_vec_convert` when concrete and emits `IFN_VEC_CONVERT` in templates. `cp_build_bit_cast` enforces complete non-array trivially-copyable destination and source types, rejects consteval-only types, rejects size mismatch, builds `BIT_CAST_EXPR`, and wraps class destinations in a target expression outside templates. `cp_check_pragma_unroll` accepts dependent values, otherwise requires a non-negative integral constant below `USHRT_MAX`, normalizing zero to one.

## State And Data Dependencies

Important mutable compiler state in this chunk includes `processing_template_decl`, `current_function_decl`, `current_class_ptr`, `current_class_type`, `omp_private_member_ignore_next`, `omp_private_member_map`, `omp_private_member_vec`, current statement lists, and global diagnostics settings. OpenMP clause processing heavily mutates `OMP_CLAUSE_*` fields, `TREE_VEC_ELT` loop vectors, statement-list bodies, and bitmaps allocated from the bitmap obstacks.

The chunk depends on GCC tree APIs and C++ front-end helpers from earlier in this file and other units: `build_omp_clause`, `make_node`, `add_stmt`, `push_stmt_list`, `pop_stmt_list`, `c_finish_omp_for`, `c_finish_omp_atomic`, `c_finish_omp_depobj`, `cp_walk_tree_without_duplicates`, `cp_build_addr_expr`, `cp_build_indirect_ref`, `cxx_mark_addressable`, `cxx_omp_create_clause_info`, `finish_call_expr`, overload resolution helpers, constexpr evaluator helpers, type-completeness helpers, mapper lookup/extraction helpers, and C/OpenMP helpers from `omp-general.h`, `gomp-constants.h`, `memmodel.h`, and `c-family/c-pragma.h`.

## Risks And Edge Cases

- `finish_omp_clauses` removal logic is pointer-sensitive. For map expansion groups, deleting only one generated clause can confuse later dependency resolution, so `grp_start_p`/`grp_sentinel` must remain consistent when adding new map expansions.
- Many clause checks differ in template mode; invalid concrete expressions may be deferred when type-dependent. Changes must preserve `processing_template_decl` paths and avoid prematurely folding dependent operands.
- Map clause duplicate tracking is split across several bitmaps with OpenMP/OpenACC-specific exceptions. Small changes can produce false duplicate diagnostics or silently drop implicit maps.
- Target implicit mapping rewrites user clauses by assuming adjacent map pairs such as `map(*this)` followed by `GOMP_MAP_FIRSTPRIVATE_POINTER`. Any producer of different clause ordering could break those assertions.
- Lambda target mapping depends on `DECL_VALUE_EXPR` because closure fields may not be laid out during the walk. This is fragile around nested lambdas, captures, explicit object parameters, and template instantiation.
- Class-iterator loop lowering rewrites both loop vectors and user-visible iterator updates. It must keep constructor/destructor/copy semantics, lastprivate restoration, and ordered/collapse behavior aligned.
- `cexpr_str::extract` manages a buffer that may point to stack allocation, heap allocation, or libcpp-translated memory. Caller lifetimes and repeated extraction need care.
- `finish_decltype_type` has explicit FIXME notes around outer local variables in `decltype` inside lambdas and nested lambda handling, so related behavior is known incomplete.
- Trait checks intentionally vary completeness requirements by trait kind. Reusing `check_trait_type` with the wrong kind can turn valid SFINAE-friendly queries into hard errors.
- Builtin pointer-member layout helpers mix compile-time folding and runtime comparisons. Anonymous unions are explicitly diagnosed as not well defined in `__builtin_is_corresponding_member`.

## Unresolved Cross-Chunk References

- The beginning of `finish_omp_clauses`, local variable initialization, earlier switch cases, `handle_field_decl`, `check_dup_generic`, `check_dup_generic_t`, `move_implicit`, and `cxx_omp_finish_clause` are before this chunk.
- Helper implementations for map parsing and expansion are outside this range: `handle_omp_array_sections`, `cp_omp_address_inspector`, `omp_addr_tokenizer::omp_parse_expr`, `cp_oacc_check_attachments`, and `omp_mappable_type`.
- OpenMP reduction handling depends on earlier/out-of-chunk helpers including `finish_omp_reduction_clause`, `cp_omp_finish_iterators`, `cp_finish_omp_clause_doacross_sink`, and mapper/reduction support routines.
- Loop validation and lowering rely on C-family helpers outside this chunk: `dependent_omp_for_p`, `c_omp_check_loop_iv_exprs`, `c_omp_check_loop_iv`, and `c_finish_omp_for`.
- Constant evaluation, diagnostics, and type-trait semantics rely on many external helpers, including `cxx_eval_constant_expression`, `cxx_constant_value`, `find_failing_clause`, `diagnose_failing_condition`, `is_xible`, `is_nothrow_xible`, `is_trivially_xible`, `layout_compatible_type_p`, and `type_order_value`.
- The parser entry points that call these finishers are outside this chunk, especially OpenMP parser functions such as `cp_parser_omp_target`, static assertion parsing, decltype parsing, builtin parsing, and trait parsing.

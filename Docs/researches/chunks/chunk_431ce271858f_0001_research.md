# Chunk Research: chunk_431ce271858f_0001

Source path: `sources/gcc/gcc/cp/constexpr.cc`
Line range: 1-8312

## Scope

This chunk covers the front portion of GCC C++ constexpr evaluation. It includes constexpr function validation and registration, the constexpr call/evaluation context structures, call caching and function-body copy management, C++26 exception support, builtin/internal-function folding, dynamic cast evaluation, aggregate/array/member/reference evaluators, bit-cast support, and the beginning of store-expression evaluation. The chunk ends mid-function inside `cxx_eval_store_expression`; later write-back details and the main dispatcher are outside this range.

## APIs and Entry Points

Externally visible or cross-file APIs in this chunk include:

- `is_instantiation_of_constexpr(tree)`: identifies constexpr template/defaulted instantiations.
- `literal_type_p(tree)`: tests whether a type is a literal type under the current dialect.
- `ensure_literal_type_for_constexpr_object(tree)`: validates constexpr variables and variables in constexpr functions.
- `retrieve_constexpr_fundef(tree)`, `register_constexpr_fundef(const constexpr_fundef &)`, and `maybe_save_constexpr_fundef(tree)`: manage the saved constexpr function definition table.
- `is_valid_constexpr_fn(tree, bool)`, `check_constexpr_ctor_body(tree, tree, bool)`, and `constexpr_fn_retval(tree)`: validate constexpr declarations and C++11 body restrictions.
- `explain_invalid_constexpr_fn(tree)`: emits delayed or contextual diagnostics for constexpr unusability.
- `cxx_constexpr_quiet_p`, `cxx_constexpr_manifestly_const_eval`, `cxx_constexpr_caller`, and `cxx_constexpr_consteval_block`: expose selected `constexpr_ctx` state to reflection support.
- `uid_sensitive_constexpr_evaluation_sentinel`, `uid_sensitive_constexpr_evaluation_checker::evaluation_restricted_p`: gate evaluation that could allocate new DECL_UIDs.
- `unshare_constructor(tree)`: deep-copies `CONSTRUCTOR` trees for mutation isolation.
- `cx_error_context()`: returns the current constexpr call stack for diagnostics.
- `find_failing_clause`, `diagnose_failing_condition`: support static assertion, assumption, and contract-style diagnostics.
- `is_std_class`, `is_std_allocator`, `var_in_constexpr_fn`, `maybe_constexpr_fn`, and `var_in_maybe_constexpr_fn`: shared classification helpers.
- `cxa_allocate_and_throw_exception(location_t, const constexpr_ctx *, tree)`: builds and throws an artificial constexpr exception object.

Important internal APIs in this chunk include `cxx_eval_call_expression`, `cxx_eval_builtin_function_call`, `cxx_eval_cxa_builtin_fn`, `cxx_eval_dynamic_cast_fn`, `cxx_eval_bare_aggregate`, `cxx_eval_vec_init`, `cxx_fold_indirect_ref`, `cxx_eval_indirect_ref`, `cxx_eval_array_reference`, `cxx_eval_component_reference`, `cxx_eval_bit_cast`, and the partial `cxx_eval_store_expression`.

## Control Flow

The early validation path starts with declaration/type checks, massages function bodies into constexpr-evaluable forms, and stores accepted bodies in `constexpr_fundef_table`. Constructors are transformed by extracting member/base initializer effects into `CONSTRUCTOR` trees via `build_constexpr_constructor_member_initializers`, with special handling for anonymous aggregates, delegating constructors, vptr/base initializers, and C++11 empty-body restrictions. Non-constructors in C++11 mode are reduced to a single return expression by `constexpr_fn_retval`.

The call evaluation path starts in `cxx_eval_call_expression`. It resolves direct callees, function pointers, vtable descriptor targets, builtins, thunks, metafunctions, allocation/deallocation functions, placement new used by `std::construct_at`, dynamic casts, and C++26 exception builtins. For constexpr functions it binds arguments with `cxx_bind_parameters_in_call`, instantiates needed templates/defaulted functions unless UID-sensitive evaluation forbids it, retrieves a saved fundef, pushes call-stack context, consults or populates `constexpr_call_table`, evaluates an unshared function body copy, then stores or rejects the cached result.

The expression evaluator helpers in this range handle folding for unary, binary, trinary, conditional, logical, vector conditional, internal function, builtin function, array reference, component reference, bit-field reference, bit-cast, aggregate initialization, vector initialization, indirect reference, and the beginning of stores. Most helpers follow the same pattern: evaluate operands using `cxx_eval_constant_expression`, honor `jump_target` for returns/breaks/throws, use `VERIFY_CONSTANT` or `reduced_constant_expression_p` only where the standard requires a completed constant value, and set `*non_constant_p` instead of issuing diagnostics when `ctx->quiet` is true.

Exception control flow is represented through `jump_target`. `throws(jump_target)` recognizes artificial heap `VAR_DECL`s created by `cxa_allocate_exception` or `void_node` in potential-expression checking. C++26 `__cxa_*`, `std::rethrow_exception`, `std::current_exception`, and uncaught-exception builtins update `caught_exceptions`, `uncaught_exceptions`, exception refcounts, heap object names, and destructor cleanup evaluation.

The aggregate/reference path constructs and mutates `CONSTRUCTOR` trees as the model of objects during constant evaluation. `init_subob_ctx` prepares child contexts for subobjects; `get_or_insert_ctor_field` and `find_array_ctor_elt` maintain constructor element order and split ranges/raw data as needed; array/member access fills in value-initialized defaults unless `CONSTRUCTOR_NO_CLEARING` indicates a still-being-initialized object where missing fields are errors.

The partial store path resolves the target object and a stack of subobject references, preevaluates scalar or modify RHS operands, rejects writes to objects outside the current evaluation or outside lifetime, handles clobbers/end-of-lifetime, expands string initializers into array constructors for element writes, validates union active-member changes, tracks const-object mutation using `TREE_READONLY` on nested constructors, then begins updating `*valp` with the new value. The report range stops before the next function after `cxx_eval_store_expression`.

## State and Data Structures

- `constexpr_fundef_table`: GC-managed hash table keyed by `constexpr_fundef::decl`; stores copied/massaged bodies, parms, and result decls for constexpr functions.
- `constexpr_call`: stores a fundef, argument bindings, three result slots indexed by `mce_value` (`mce_false`, `mce_unknown`, `mce_true` via `1 + int(mce)`), and a cached hash.
- `constexpr_call_table`: GC-managed cache of evaluated calls. `unknown_type_node` marks in-progress recursion, `error_mark_node` marks erroneous or uncacheable results.
- `constexpr_global_ctx`: per outermost evaluation state, including variable/temporary value map, constexpr operation count, artificial heap vars, caught exceptions, pending cleanups, modifiable set, consteval block decl, heap deallocation count, uncaught exception count, first failed contract statement, non-constant contract flag, and metafunction-called flag.
- `modifiable_tracker`: temporary guard that prevents subexpression evaluation from mutating values outside its own set and clears newly inserted values on destruction.
- `constexpr_ctx`: per nested evaluation context containing the global context, current call, loop save expressions, current constructor and object, switch state, parent aggregate context, quiet/strict flags, and manifest constant-evaluation mode.
- `fundef_copies_table`: per-function freelist of unshared body copies. It avoids evaluating shared function bodies recursively and intentionally is not GC-deletable to avoid UID perturbation.
- `call_stack`, `call_stack_tick`, `last_cx_error_tick`: diagnostic context stack and freshness tracking.
- Artificial heap/exception object identity is encoded in `DECL_NAME` values such as `heap_uninit_identifier`, `heap_identifier`, vector heap variants, and `heap_deleted_identifier`, plus `DECL_EXCEPTION_REFCOUNT`.
- Constructor flags are significant state: `CONSTRUCTOR_NO_CLEARING` means missing elements are not implicitly zero/value initialized yet, `CONSTRUCTOR_ZERO_PADDING_BITS` tracks padding treatment, `CONSTRUCTOR_MUTABLE_POISON` affects mutable member reads, and `TREE_READONLY` records that const semantics now apply after construction.

## Dependencies

This chunk depends heavily on GCC C++ frontend tree infrastructure from `cp-tree.h`, generic tree folding/building APIs, diagnostics, template instantiation, overload/build-call helpers, class hierarchy lookup, aggregate initialization, builtin folding, sanitizer/internal-function identifiers, reflection/metafunction support, contract state, and C++ dialect flags.

Notable called APIs/macros from outside this chunk include `cxx_eval_constant_expression`, `potential_constant_expression`, `potential_rvalue_constant_expression`, `require_potential_rvalue_constant_expression`, `require_potential_rvalue_constant_expression_fncheck`, `copy_fn`, `cp_walk_tree`, `cp_tree_equal`, `iterative_hash_template_arg`, `instantiate_decl`, `synthesize_method`, `process_metafunction`, `lookup_base`, `convert_to_base_statically`, `finish_call_expr`, `fold_builtin_call_array`, `fold_builtin_source_location`, `fold_builtin_is_*`, `native_encode_initializer`, `native_interpret_*`, `clear_type_padding_in_mask`, `build_special_member_call`, `build_value_init`, `digest_init`, `expand_vec_init_expr`, `build_ctor_subob_ref`, `next_aggregate_field`, and many tree classification macros.

Dialect and option dependencies are pervasive: C++14 relaxes constructor/function body restrictions, C++17 enables implicit lambda constexpr, C++20 enables constexpr destructors, allocation, mutable union changes, and bit-cast support paths, C++23 changes invalid constexpr diagnostics and non-literal variables in constexpr functions, and C++26 enables virtual-base constexpr ctors/dtors, dynamic-cast refinements, and constexpr exception machinery.

## Risks and Edge Cases

- Call caching is correctness-sensitive. Results are suppressed for non-constant arguments, heap side effects, metafunction calls, failed contracts, non-reduced results, and context dependence on `manifestly_const_eval`; missing one of these could reuse a stale result.
- UID-sensitive evaluation deliberately refuses instantiation/body copying. Incorrectly bypassing `uid_sensitive_constexpr_evaluation_p` could perturb DECL_UID generation and change compiler behavior outside constexpr folding.
- `CONSTRUCTOR_NO_CLEARING` is central to detecting uninitialized reads. Clearing it too early can hide bugs; leaving it too long can reject valid value-initialized objects.
- Array constructor lookup supports indexed, unindexed, `RANGE_EXPR`, and `RAW_DATA_CST` encodings. The splitting logic in `find_array_ctor_elt` mutates constructor layout and is easy to break for sparse arrays, strings, raw byte data, or insertion during evaluation.
- Union active-member state is encoded as constructor element zero. C++20 and later allow more lifetime starts, but this chunk still rejects changes lacking a valid member access expression or trivial default constructor; array subobject rules are explicitly marked confused and temporarily permissive.
- Const mutation diagnostics rely on `TREE_READONLY` propagation across nested constructors. This is subtle for constructors, destructors, delegating constructors, empty bases, fake base types, and mutable subobjects.
- Exception support uses artificial heap objects plus reference counts. Misbalanced `caught_exceptions`, `uncaught_exceptions`, or `DECL_EXCEPTION_REFCOUNT` updates could create false leaks, double frees, or missed destructor evaluations.
- `cxx_eval_dynamic_cast_fn` depends on vtable pointers and base accessibility. It has special behavior for reference casts before C++26 or without exceptions versus C++26 exception paths.
- `cxx_fold_indirect_ref` intentionally folds cases that generic folding avoids, including component/base paths and pointer-plus offsets. It must preserve union accesses for diagnostics and avoid reinterpret-cast folding.
- Builtin folding uses a quiet subcontext for arguments and has special string handling. Returning pointers into substituted `STRING_CST`s needs repair so the result points back into the original operand.
- `cxx_eval_bit_cast` depends on native byte encoding, target CHAR_BIT/BITS_PER_UNIT, padding masks, endianness, and exclusions for union, pointer, member pointer, reference, and volatile subobjects.
- This chunk ends before the completion of `cxx_eval_store_expression`; any conclusions about final store return behavior, post-store cleanup, increment/decrement handling, and the main evaluator dispatch require the next chunk.

## Unresolved Cross-Chunk References

- `cxx_eval_constant_expression` is the central dispatcher called throughout this chunk but is not defined in the requested range.
- `find_heap_var_refs` is forward-declared in this chunk but not defined here.
- The remainder of `cxx_eval_store_expression` and subsequent store/update helpers continue after line 8312.
- Any outermost evaluation setup/teardown, cleanup execution, heap leak checks, contract final diagnostics, and public wrappers around constant evaluation are outside this chunk.
- Potential-expression checking functions and many diagnostic helpers are referenced but defined elsewhere or later in the file.
- Reflection/metafunction behavior is delegated to external reflection code; this chunk only exposes context accessors and cache invalidation through `metafns_called`.
- Contract handling is represented in `constexpr_global_ctx` and call-cache rejection, but actual contract evaluation paths are outside or later than this range.

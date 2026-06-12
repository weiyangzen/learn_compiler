# Research: sources/gcc/gcc/cp/constexpr.cc

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_431ce271858f_0001: lines 1-8312
- chunk_497b95d273e3_0002: lines 8313-13267

## Synthesized Findings

### chunk_431ce271858f_0001 lines 1-8312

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


### chunk_497b95d273e3_0002 lines 8313-13267

# Chunk Research: chunk_497b95d273e3_0002

Source path: `sources/gcc/gcc/cp/constexpr.cc`  
Line range: 8313-13267

## Scope

This chunk contains the tail of `cxx_eval_store_expression`, the statement and loop evaluators, the main constexpr evaluator dispatcher, outermost constant-expression orchestration, constant folding/cache entry points, static-initializer helpers, the potential-constant-expression predicate engine, and final constexpr cleanup. It is the central execution path for C++ constant evaluation in this file.

Because the chunk starts inside `cxx_eval_store_expression`, some setup for object-path resolution, target/value lookup, zero-initialization flags, union activation, and const-object detection is defined in the previous chunk. The visible tail still shows how evaluated initializer values are committed into the constexpr value map and enclosing constructors.

## APIs And Entry Points

- `cxx_eval_increment_expression(ctx, t, lval, non_constant_p, overflow_p, jump_target)` evaluates pre/post increment and decrement by evaluating the operand as a glvalue, loading its value, folding the modified value, and delegating the write to `cxx_eval_store_expression`.
- `label_matches(ctx, jump_target, stmt)` is the jump-target matcher used while statement evaluation is skipping toward labels or switch cases.
- `cxx_eval_statement_list(ctx, t, non_constant_p, overflow_p, jump_target)` evaluates `STATEMENT_LIST` nodes for side effects, returning the last value for statement expressions.
- `cxx_eval_loop_expr(ctx, t, non_constant_p, overflow_p, jump_target)` evaluates `LOOP_EXPR`, `DO_STMT`, `WHILE_STMT`, and `FOR_STMT`, including condition-preparation binds and cleanups.
- `cxx_eval_switch_expr(ctx, t, non_constant_p, overflow_p, jump_target)` evaluates `SWITCH_EXPR`/`SWITCH_STMT`, uses `jump_target` to select cases, and handles default-label replay.
- `lookup_placeholder(ctx, lval, type)` resolves `PLACEHOLDER_EXPR` references to the object currently under initialization.
- `inline_asm_in_constexpr_error(loc, fundef_p)` emits diagnostics for inline asm in constexpr contexts.
- `maybe_warn_about_constant_value(loc, decl)` warns for manifest constant evaluation of `std::hardware_destructive_interference_size` when ABI variability is relevant.
- `build_new_constexpr_heap_type(ctx, elt_type, cookie_size, full_size, arg_size, non_constant_p, overflow_p, jump_target)` reconstructs the artificial type used for constexpr heap objects, including cookie-bearing arrays.
- `merge_jump_target(loc, ctx, r, non_constant_p, jump_target, jmp_target)` combines a primary exception/jump with a cleanup exception, diagnosing `std::terminate` cases.
- `cxx_eval_constant_expression(ctx, t, lval, non_constant_p, overflow_p, jump_target)` is the main recursive evaluator and dispatches by `TREE_CODE`.
- `instantiate_constexpr_fns(t)` and helper `instantiate_cx_fn_r` instantiate constexpr functions needed for manifest constant evaluation.
- `find_heap_var_refs` and `find_immediate_fndecl` are tree walkers used after evaluation to reject leaked heap objects and returned immediate-function addresses.
- `mark_non_constant(t)` clears C++ constant-expression status while preserving middle-end invariants for invariant addresses.
- `check_for_failed_contracts(ctx)` validates remembered contract failures/non-constant contract predicates after otherwise successful evaluation.
- `cxx_eval_outermost_constant_expr(t, allow_non_constant, strict, manifestly_const_eval, constexpr_dtor, object)` is the top-level orchestration wrapper around recursive evaluation.
- Public wrappers in this chunk:
  - `cxx_constant_value`
  - `cxx_constant_dtor`
  - `fold_simple`
  - `fold_to_constant`
  - `clear_cv_and_fold_caches`
  - `maybe_constant_value`
  - `fold_non_dependent_expr`
  - `maybe_fold_non_dependent_expr`
  - `fold_non_dependent_init`
  - `maybe_constant_init` overloads
  - `cxx_constant_init`
  - `potential_constant_expression_1` wrapper
  - `potential_constant_expression`
  - `potential_rvalue_constant_expression`
  - `require_potential_constant_expression`
  - `require_potential_rvalue_constant_expression`
  - `require_potential_rvalue_constant_expression_fncheck`
  - `require_rvalue_constant_expression`
  - `is_constant_expression`
  - `is_rvalue_constant_expression`
  - `require_constant_expression`
  - `is_static_init_expression`
  - `is_nondependent_constant_expression`
  - `is_nondependent_static_init_expression`
  - `decl_implicit_constexpr_p`
  - `fini_constexpr`

## Control Flow

### Store-expression tail

The chunk opens after target-path discovery in `cxx_eval_store_expression`. The visible logic:

- Rejects modifications of const objects after initialization has completed. It can diagnose through `modifying_const_object_error`, set `*non_constant_p`, and return the original expression.
- For non-preevaluated class initialization, creates or reuses a destination `CONSTRUCTOR`, sets a nested context with `new_ctx.ctor` and `new_ctx.object`, strips simple `TARGET_EXPR` wrappers, and evaluates the initializer.
- Recomputes the value-map pointer after evaluation because the global hash table or nested constructor storage may have moved or been mutated.
- Commits the final value into `*valp`, handling empty-base initialization, clobber assignment, constructor replacement-in-place, and direct scalar value assignment.
- Marks initialized const aggregate constructors `TREE_READONLY` unless initializing `*this`, where readonly propagation is left to the caller.
- Propagates `TREE_CONSTANT`, `TREE_SIDE_EFFECTS`, and union `CONSTRUCTOR_NO_CLEARING` changes through enclosing constructors.
- Handles complex-part writes by trying to canonicalize `COMPLEX_EXPR` into `COMPLEX_CST`.

### Statement, loop, and switch execution

`cxx_eval_statement_list` walks statement iterators in order. When `jump_target` represents a pending continue or label/case search, it skips statements until `label_matches` clears the target. It evaluates the last non-void statement in a statement expression as `vc_prvalue`; other statements are discarded. Evaluation stops on `non_constant_p`, return, break, throw, or unresolved jump.

`cxx_eval_loop_expr` normalizes loop node variants into body/condition/increment/condition-prep/cleanup pieces. It evaluates `FOR_INIT_STMT` once, then iterates until condition false, a jump, non-constant state, throw, or `constexpr_loop_limit` exhaustion. It has special handling for `WHILE_COND_PREP` and `FOR_COND_PREP` BIND_EXPR state: condition variables are cleared before reevaluation, nested `CLEANUP_STMT` bodies are evaluated while cleanup expressions are deferred, and `destroy_value_checked` clears condition variables after each condition evaluation.

`cxx_eval_switch_expr` evaluates and verifies the switch condition, requires it to reduce to `INTEGER_CST`, then stores the selected value in `*jump_target`. It evaluates the body with a local `constexpr_switch_state`. If the first pass saw `default:` but no case matched, it replays the body in default-processing mode. Final switch or break jumps are consumed.

### Main recursive evaluator

`cxx_eval_constant_expression` first handles active jump skipping: only node kinds that can contain labels/cases/controlled statements are considered while searching for the landing point. It then rejects `error_mark_node` operands, sets the diagnostic location sentinel, strips location wrappers, handles literal constants, and enforces `constexpr_ops_limit`.

The large `switch (TREE_CODE (t))` is the evaluator dispatcher. Important visible paths include:

- Declarations:
  - `RESULT_DECL`, `VAR_DECL`, `CONST_DECL`, and `PARM_DECL` consult `ctx->global` value storage, reject outside-lifetime reads, handle empty class loads, apply P2280 unknown-reference allowances, and emit non-const-variable diagnostics.
  - `DECL_EXPR` rejects disallowed static/thread local definitions in constexpr flow, ensures deferred local static constant variables get compiled, initializes aggregate/vector locals through a fresh constructor in the value map, and stores evaluated initializers.
- Calls and temporaries:
  - `CALL_EXPR` and `AGGR_INIT_EXPR` delegate to `cxx_eval_call_expression`.
  - `TARGET_EXPR` validates literal temporary type, reuses an already-evaluated slot, constructs aggregate/vector temporaries in a nested context, evaluates the initializer once, records full-expression cleanup, and optionally returns the slot for glvalue use.
- Assignment and references:
  - `INIT_EXPR`/`MODIFY_EXPR` delegate to `cxx_eval_store_expression`.
  - `MEM_REF`/`INDIRECT_REF`, `ADDR_EXPR`, `ARRAY_REF`, `COMPONENT_REF`, `BIT_FIELD_REF`, and placeholder paths delegate to earlier helper evaluators.
- Control and exception flow:
  - `RETURN_EXPR`, `BREAK_STMT`, `CONTINUE_STMT`, `EXIT_EXPR`, and allowed compiler-generated `GOTO_EXPR` communicate through `jump_target`.
  - `TRY_BLOCK`, `TRY_CATCH_EXPR`, `TRY_FINALLY_EXPR`, `EH_ELSE_EXPR`, `CLEANUP_POINT_EXPR`, `MUST_NOT_THROW_EXPR`, and `CLEANUP_STMT` model C++26 constexpr exception propagation and cleanup behavior.
  - `merge_jump_target` diagnoses double-exception cleanup paths that imply `std::terminate`.
- Operators:
  - Unary, binary, logical, vector conditionals, vector init, vector permute, bit-cast, conversions, and casts are delegated to specialized helpers or folded locally.
  - Conversion handling enforces reinterpret-cast bans, pointer-to-arithmetic restrictions under strict mode, pre-C++26 `void*` to object-pointer restrictions, C++26 P2738 similar-type checks, pointer-to-member expansion, null reference diagnostics, and constexpr heap artificial-type retagging.
- Unsupported constructs:
  - Before C++26, `THROW_EXPR` is rejected.
  - `LAMBDA_EXPR`, new/delete tree forms, `MODOP_EXPR`, `VA_ARG_EXPR`, offsets/baselinks, OpenMP/OpenACC statements, and unknown statement codes are rejected as not constant expressions in this evaluator path.
- Contracts:
  - `ASSERTION_STMT`, `PRECONDITION_STMT`, and `POSTCONDITION_STMT` record the first failed or non-constant contract in `ctx->global`, evaluating contract conditions quietly under a `modifiable_tracker`.

The function returns the original expression when evaluation is non-constant but non-diagnostic contexts allow fallback, otherwise the reduced tree. It asserts against unexpected `void_node` results for non-void expressions outside discard context.

### Outermost evaluation

`cxx_eval_outermost_constant_expr` constructs a fresh `constexpr_global_ctx` and `constexpr_ctx`, chooses the initialized type, detects immediate function calls, and prepares aggregate/vector destination constructors. For constexpr destructor evaluation it unshares the current initializer, temporarily marks the object as not initialized by a constant expression, and evaluates destructor effects against the copy.

It then:

- Disables `-frounding-math` for manifest constant evaluation.
- Disables UID-sensitive evaluation when manifest constant evaluation is semantically required.
- Instantiates constexpr functions named in manifestly constant-evaluated expressions.
- Runs `cxx_eval_constant_expression`.
- Diagnoses uncaught exceptions and invalid residual jumps.
- Evaluates deferred cleanups in reverse order.
- Rejects mutable-poisoned constructors, leaked constexpr heap allocations, returned references to heap/exception objects, returned immediate-function addresses, and reflection consteval-only smuggling.
- Runs `verify_constant` unless evaluating a constexpr destructor.
- Rejects incompletely initialized constructors still carrying `CONSTRUCTOR_NO_CLEARING`.
- Handles `allow_non_constant` fallback by returning `t`, wrapping TREE_CONSTANT-but-invalid values with `mark_non_constant`, or returning `error_mark_node` for required constants.
- Checks recorded contracts after general verification.
- Unshares and type-adjusts class constructors, optionally wrapping them in `TARGET_EXPR`, preserves target flags, and preserves expression location.

### Folding, caching, and initialization wrappers

`fold_simple_1`, `fold_simple`, and `fold_to_constant` provide low-cost constant folding without full constexpr execution.

`maybe_constant_value` is the non-required constant-value entry point. It uses `cv_cache` for mce-unknown expression reductions, opportunistically replaces cached operands before evaluation to avoid quadratic behavior, avoids full evaluation for dependent or unevaluated non-MCE operands, and skips caching when `uid_sensitive_constexpr_evaluation_checker` reports restricted evaluation.

`fold_non_dependent_expr_template` handles template contexts by instantiating non-dependent expressions, folding/evaluating them under a `processing_template_decl_sentinel`, and preserving non-constant overflow behavior. `fold_non_dependent_expr`, `maybe_fold_non_dependent_expr`, and `fold_non_dependent_init` wrap this for non-template and template callers.

`maybe_constant_init_1` unwraps expression statements, void conversions, `INIT_EXPR` subobject-safe cases, and `TARGET_EXPR` wrappers before deciding whether to evaluate a static initializer. It uses stricter rules for automatic variables and for `constexpr`/`constinit`, forces manifest constant evaluation for static storage, and returns bare constructors instead of target expressions where possible.

### Potential constant-expression analysis

`potential_constant_expression_1` is a conservative predicate engine used before or instead of full evaluation. It recursively checks whether an expression could be constant under current language rules and flags. It tracks a `jump_target` to model returns, breaks, continues, and C++26 possible throws without executing the program.

Notable behavior:

- Volatile lvalue-to-rvalue conversions fail.
- Current function parameters fail only when `now` and rvalue use demand an actual current value, with allowances for dependent, incomplete, and empty-class types.
- Calls require constexpr-compatible callees, allowed builtins/internal functions, replaceable allocation functions in C++20 contexts, placement new in `std::construct_at`, dynamic-cast/cxa builtins, or other permitted cases. In C++26 it can treat argument throws as enough to make the containing call potentially constant even if the callee itself is non-constexpr.
- Local non-constant static or thread-local definitions inside constexpr context fail.
- Loops and switches recursively inspect relevant pieces and use `check_for_return_continue` to detect returns/continues/breaks/possible throws in bodies that are not always executed.
- Short-circuit logical expressions and conditionals use trial constant evaluation of the condition to avoid checking unreachable branches where possible.
- Language-version gates cover lambdas before C++17, new/delete before C++20, virtual calls and polymorphic `typeid` before C++20, labels before C++23, and throws before C++26.
- OpenMP/OpenACC, coroutine expressions, template-for statements, `va_arg`, transactions, ObjC non-constant expressions, and unexpected ASTs are rejected.

The public predicate wrappers configure `want_rval`, `strict`, `now`, `fundef_p`, and diagnostic flags for the major client needs: potential expression checks, rvalue checks, required checks, current-context checks, static-init checks, and nondependent constant/static-init checks.

## State

- `ctx->global` is the main mutable state carrier. This chunk reads and mutates value mappings through `get_value`, `get_value_ptr`, `put_value`, `clear_value`, and `destroy_value_checked`.
- `ctx->ctor` and `ctx->object` describe the aggregate/vector/class object currently being initialized. This state is threaded into nested `constexpr_ctx` instances for target expressions, declaration initialization, aggregate storage, and placeholder lookup.
- `jump_target` encodes control flow and exception flow. It can hold `RETURN_EXPR`, `BREAK_STMT`, `CONTINUE_STMT`, `EXIT_EXPR`, `LABEL_DECL`, `INTEGER_CST` switch selectors, exception `VAR_DECL`s, and a conservative `void_node` marker in potential-expression analysis for possible C++26 throws.
- `non_constant_p` and `overflow_p` are propagated through all recursive evaluators. Many paths return the original tree after setting `non_constant_p` so callers can continue in permissive/fallback modes.
- Constructor flags are semantic state:
  - `TREE_CONSTANT`
  - `TREE_SIDE_EFFECTS`
  - `TREE_READONLY`
  - `CONSTRUCTOR_NO_CLEARING`
  - `CONSTRUCTOR_ZERO_PADDING_BITS`
  - `CONSTRUCTOR_MUTABLE_POISON`
  - `CONSTRUCTOR_PLACEHOLDER_BOUNDARY`
- `constexpr_global_ctx::cleanups` collects deferred full-expression and target cleanups. `CLEANUP_EH_ONLY` cleanups use a `NULL_TREE` marker.
- `constexpr_global_ctx::heap_vars` tracks constexpr heap allocation/deallocation state and is checked for leaks and returned heap references after evaluation.
- `constexpr_global_ctx::caught_exceptions` records caught exception objects and handler types during `TRY_BLOCK` handling.
- `constexpr_global_ctx::contract_statement` and `contract_condition_non_const` record contract failures for post-evaluation processing.
- Static file state in this chunk:
  - `cv_cache`, a GC-managed `hash_map<tree, tree>` for `maybe_constant_value`.
  - `constexpr_call_table` and `fundef_copies_table` are nulled by `fini_constexpr`.
- Global options and language state affect behavior: `cxx_dialect`, `flag_contracts`, `flag_exceptions`, `flag_enforce_eh_specs`, `flag_reflection`, `flag_implicit_constexpr`, `flag_rounding_math`, `processing_template_decl`, `cp_unevaluated_operand`, `constexpr_loop_limit`, `constexpr_ops_limit`, `warn_interference_size`, and `uid_sensitive_constexpr_evaluation_value`.

## Dependencies

Visible code depends heavily on helpers, macros, and GCC tree APIs defined earlier in this file or elsewhere:

- Earlier constexpr evaluators: `cxx_eval_call_expression`, `cxx_eval_bare_aggregate`, `cxx_eval_indirect_ref`, `cxx_eval_unary_expression`, `cxx_eval_binary_expression`, `cxx_eval_logical_expression`, `cxx_eval_array_reference`, `cxx_eval_component_reference`, `cxx_eval_bit_field_ref`, `cxx_eval_conditional_expression`, `cxx_eval_vector_conditional_expression`, `cxx_eval_vec_init`, `cxx_eval_trinary_expression`, `cxx_eval_bit_cast`, and `cxx_fold_indirect_ref`.
- Earlier diagnostics and validation: `verify_constant`, `VERIFY_CONSTANT`, `reduced_constant_expression_p`, `verify_constructor_flags`, `diagnose_std_terminate`, `diagnose_uncaught_exception`, `outside_lifetime_error`, `non_const_var_error`, `modifying_const_object_error`, `explain_invalid_constexpr_fn`, `explain_non_literal_class`, and vector-init diagnostics.
- Earlier object/model helpers: `initialized_type`, `adjust_temp_type`, `unshare_constructor`, `target_expr_needs_replace`, `get_or_insert_ctor_field`, `is_this_parameter`, `destroy_value_checked`, `p2280_active_p`, `same_type_ignoring_tlq_and_bounds_p`, allocation helper recognizers, reflection helpers, and constexpr heap identifiers.
- GCC tree infrastructure: `TREE_CODE`, `TREE_OPERAND`, `TREE_TYPE`, `TREE_CONSTANT`, `TREE_SIDE_EFFECTS`, `TREE_OVERFLOW`, `CONSTRUCTOR_ELTS`, `build_constructor`, `build_fold_addr_expr_with_type`, `fold_build*`, `const_binop`, `cp_walk_tree_without_duplicates`, `tsi_range`, `hash_set`, `auto_vec`, and many C++ front-end tree node accessors.
- C++ front-end semantic helpers: constexpr function instantiation, `decl_constant_value`, `decl_really_constant_value`, `decl_maybe_constant_var_p`, `literal_type_p`, `maybe_constexpr_fn`, `builtin_valid_in_constant_expr_p`, `handler_match_for_exception_type`, concepts/requires evaluation, and module/export warning state.

## Risks And Edge Cases

- `cxx_eval_store_expression` mutates nested constructors through pointers into `ctx->global` storage. The visible recomputation of `valp` after initializer evaluation is essential; missing any similar recomputation in adjacent code risks writing through stale hash-table or constructor pointers.
- Constructor flag propagation is subtle. Failing to update `TREE_CONSTANT`, `TREE_SIDE_EFFECTS`, `TREE_READONLY`, `CONSTRUCTOR_NO_CLEARING`, or zero-padding metadata can misclassify values as constant or fully initialized.
- Loop condition-prep cleanup handling manually descends nested statement lists and defers cleanup expressions. Off-by-one errors in `cond_cleanup_depth` or incorrect `jump_target` handling could double-run or skip destructors.
- `jump_target` is overloaded for labels, switches, loop control, returns, and exceptions. Any new tree code path that forgets to clear or preserve it can silently skip evaluation or report spurious “outside loop/switch” diagnostics.
- C++26 constexpr exceptions introduce paths where a cleanup throwing during another throw must diagnose `std::terminate`; `merge_jump_target` centralizes this, but callers must pass separate cleanup jump targets.
- Conversion handling for `void*`, heap sentinels, pointer-to-member constants, references, and reflection/consteval-only objects is tightly coupled to language-version gates and artificial GCC tree shapes.
- The `cv_cache` is intentionally not aware of `mce_value`. The code avoids it for non-unknown MCE modes, but comments note possible reuse improvements; accidental cross-mode caching could change manifest constant evaluation semantics.
- `maybe_constant_value` caches by original tree only when UID-sensitive evaluation was not restricted. Caching restricted evaluations could cause warning-dependent template instantiation or semantic differences.
- `potential_constant_expression_1` is conservative and sometimes executes trial constant evaluation of loop/condition operands. It must avoid instantiating or diagnosing too much in quiet/template contexts while still detecting impossible constexpr bodies.
- Static/thread-local local variable handling differs between actual evaluation and potential-expression checking. Inconsistent predicate/evaluator behavior would produce confusing accept/reject differences.
- Contract handling records failures during recursive evaluation but reports after otherwise successful evaluation. Changes to early returns must preserve that final `check_for_failed_contracts` path.
- `fini_constexpr` only nulls two GC table pointers. Any future static cache introduced for constexpr processing needs a clear/finalization story consistent with `clear_cv_and_fold_caches`.

## Unresolved Cross-Chunk References

- The beginning of `cxx_eval_store_expression` is outside this chunk. The earlier portion defines target decomposition, path/index arrays, `preeval`, `activated_union_member_p`, empty-base handling, and const-object detection that this tail relies on.
- Many specialized evaluator helpers called by `cxx_eval_constant_expression` are defined before line 8313. The merged report should connect each dispatcher case here to those earlier helper implementations.
- `constexpr_global_ctx` and `constexpr_ctx` are defined earlier; this chunk assumes their value maps, cleanup vectors, heap tracking, and flags.
- Diagnostic helpers for exceptions, non-literal classes, invalid constexpr functions, lifetime, and const modification are mostly earlier definitions.
- Heap artificial identifiers such as `heap_identifier`, `heap_uninit_identifier`, `heap_vec_identifier`, `heap_vec_uninit_identifier`, and `heap_deleted_identifier` are referenced here but introduced earlier.
- Reflection helpers such as `REFLECTION_TYPE_P`, `REFLECT_EXPR_P`, `consteval_only_p`, and `check_out_of_consteval_use` are external to this visible chunk.
- The `gt-cp-constexpr.h` include at the end depends on GCC's generated GTY machinery; the generation contract is outside this source chunk.

## Chunk Integration Notes

- This chunk is the second and final visible major half of `constexpr.cc` for runtime constant evaluation and public predicate wrappers. The previous chunk should supply the data-model definitions and lower-level evaluators; this chunk supplies the dispatcher and externally used wrappers.
- For a merged per-file report, treat `cxx_eval_constant_expression` and `cxx_eval_outermost_constant_expr` as the main spine. Most earlier helpers plug into dispatcher cases, while most later/public APIs in this chunk are thin policy wrappers around those two functions or around `potential_constant_expression_1`.
- The report should distinguish actual evaluation (`cxx_eval_*`, mutating `ctx->global`) from potentiality checking (`potential_constant_expression_1`, mostly structural and conservative). They share concepts but have different side-effect and diagnostic contracts.


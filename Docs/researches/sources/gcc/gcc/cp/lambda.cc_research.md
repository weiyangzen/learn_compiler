# Research: sources/gcc/gcc/cp/lambda.cc

## Purpose
`sources/gcc/gcc/cp/lambda.cc` implements the semantic lowering for GCC C++ lambda expressions. It builds lambda IR nodes, synthesizes closure record types, creates capture fields and proxy variables, manages implicit/default capture behavior including `this`, constructs the closure object expression, adds conversion operators for non-capturing lambdas, tracks mangling scope/discriminators, and prunes unnecessary captures after body analysis. The file is the front-end bridge from parsed lambda syntax to concrete closure class and `operator()` machinery.

## Important APIs/Data Structures
- `LAMBDA_EXPR` `tree` nodes: created by `build_lambda_expr`, then populated with capture mode, capture list, closure type, pending proxies, and scope metadata.
- Closure `RECORD_TYPE`: created by `begin_lambda_type`, attached bidirectionally to the `LAMBDA_EXPR`.
- Capture lists: `LAMBDA_EXPR_CAPTURE_LIST(lambda)` stores `TREE_LIST` nodes whose purpose is the generated capture field and whose value is the original initializer/captured expression.
- Capture field typing helpers: `type_deducible_expression_p` and `lambda_capture_field_type`.
- Capture proxy helpers: `is_capture_proxy`, `is_normal_capture_proxy`, `strip_normal_capture_proxy`, `build_capture_proxy`, `insert_capture_proxy`, `insert_pending_capture_proxies`.
- Capture creation/orchestration: `add_capture`, `add_default_capture`, `lambda_expr_this_capture`, `push_capture_proxies`, `register_capture_members`.
- Scope/mangling support: `start_lambda_scope`, `finish_lambda_scope`, `record_lambda_scope`, `record_lambda_scope_discriminator`, `record_lambda_scope_sig_discriminator`, and the `lambda_discriminator`/`lambda_sig_count` structs.
- Conversion operator synthesis: `maybe_add_lambda_conv_op`, plus helpers `prepare_op_call`, `generic_lambda_fn_p`, `lambda_static_thunk_p`, `call_from_lambda_thunk_p`.
- End-of-body cleanup: `prune_lambda_captures` removes unused implicit captures of constant variables after the function body is known.

## Control Flow
Lambda construction starts with `build_lambda_expr`, which allocates a fresh `LAMBDA_EXPR` node and initializes all capture-related slots to empty defaults. `begin_lambda_type` then creates the closure class as an anonymous `RECORD_TYPE`, marks it as struct-like for temporary aggregate-style construction, links it back to the lambda expression, initializes literal-type assumptions for C++17+, clears basetypes, and begins the class definition.

Capture handling is staged. `add_capture` receives an identifier plus capture initializer and decides whether the capture is by copy, by reference, `this`, explicit init-capture, pack expansion, or VLA capture. It computes the field type with `lambda_capture_field_type`, validates completeness and reference constraints, manufactures the hidden field name (prefixed with `__`), creates the `FIELD_DECL`, records special flags such as `DECL_NORMAL_CAPTURE_P` or `DECL_VLA_CAPTURE_P`, appends the capture to `LAMBDA_EXPR_CAPTURE_LIST`, and if the closure function is already available builds a corresponding proxy immediately. `register_capture_members` later finalizes the queued field declarations on the closure type.

Proxy generation is the key name-resolution integration layer. `build_capture_proxy` takes a closure field and produces an artificial local `VAR_DECL` whose `DECL_VALUE_EXPR` references the appropriate closure member access. It adjusts types for non-mutable by-value captures, `this`, pack expansions, and VLA reconstruction. For normal captures it also records `DECL_CAPTURED_VARIABLE` so the proxy can still be tied back to the original entity. Depending on whether the lambda function exists yet, the proxy is either pushed directly, inserted into the function body statement list, or queued in `LAMBDA_EXPR_PENDING_PROXIES` for later insertion by `insert_pending_capture_proxies`.

Implicit/default captures follow a search outward through nested lambda scopes. `lambda_expr_this_capture` resolves or creates the effective `this` capture for a lambda, respecting unevaluated context, preexisting outer captures, default-capture mode, NSDMI contexts, and non-lambda member functions. If capture is needed across multiple nested lambdas, it builds a `lambda_stack` and delegates to `add_default_capture` so each intervening closure receives the correct synthesized capture. `maybe_resolve_dummy` and `maybe_generic_this_capture` defer `this` capture until member-call resolution proves it is required.

Closure object construction is handled by `build_lambda_object`. It walks the capture list, normalizes each capture initializer, marks source decls as used, special-cases array captures and direct-initialization semantics for copy captures, and builds an `init_list_type_node` `CONSTRUCTOR`. It temporarily clears `CLASSTYPE_NON_AGGREGATE` on the closure type so `finish_compound_literal` can create the closure object expression, then restores the non-aggregate property.

Lambda call operator lookup is centralized in `lambda_function`, which maps either a lambda expression or closure type to its `operator()`, carefully avoiding forced instantiation of incomplete template instantiations.

For non-capturing lambdas, `maybe_add_lambda_conv_op` synthesizes conversion-to-function-pointer support. It first rejects capturing/default-capturing/explicit-object lambdas, then determines whether the call operator is generic. For static lambdas it emits only a conversion function returning the decayed `operator()`. For ordinary non-capturing lambdas it also emits a static thunk (`_FUN`) that calls `operator()` with a null object argument, then emits a conversion function returning the thunk address. Generic lambdas use delayed/dependent call construction and inherited template parameters so the conversion machinery remains template-correct.

At the end of lambda body processing, `finish_lambda_function` finalizes the body and then calls `prune_lambda_captures`. That walk records which constant capture proxies are actually referenced after folding. If an implicitly captured constant variable is completely optimized away, the routine splices the corresponding capture out of the capture list, closure field chain, block vars, and proxy declaration sites before the final `finish_function`/`expand_or_defer_fn` step.

## Dependencies
- `cp-tree.h` is the core dependency: it defines lambda tree accessors, declaration flags, type predicates, lookup helpers, and front-end globals.
- `decl.h`, `cgraph.h`, `tree-iterator.h`, `gimplify.h`, `target.h`, `flags.h`, `contracts.h`, and `toplev.h` provide declaration construction, iteration helpers, compilation hooks, option flags, and contract-wrapper stripping.
- The file relies heavily on global parser/semantic state such as `current_class_type`, `current_function_decl`, `current_binding_level`, `processing_template_decl`, `cp_unevaluated_operand`, `current_template_depth`, and ABI-version helpers.
- It depends on function/class synthesis helpers defined elsewhere, including `begin_class_definition`, `finish_member_declaration`, `start_preparsed_function`, `finish_function`, `expand_or_defer_fn`, overload/call builders, and mangling support.

## Integration Points
- Parser-side lambda handling creates `LAMBDA_EXPR`s and feeds explicit capture information into `add_capture`; later parsing of the body uses `push_capture_proxies` so ordinary name lookup resolves to proxy vars.
- Closure class generation integrates with the general class front-end through field declarations, method insertion via `add_method`, and function synthesis through `start_preparsed_function`/`finish_function`.
- Name lookup and specialization machinery are connected through `register_local_specialization`, `retrieve_local_specialization`, and the proxy declarations’ `DECL_VALUE_EXPR`.
- Mangling/ABI code consumes `LAMBDA_EXPR_EXTRA_SCOPE` and discriminator fields populated by the lambda-scope recording functions.
- Code generation is influenced by the synthesized conversion operators and thunks from `maybe_add_lambda_conv_op`, which become ordinary front-end methods and functions.
- Optimization and constant folding feed back into semantics through `prune_lambda_captures`, making this file sensitive to when expressions become folded away.

## Risks
- Capture semantics are easy to regress because the same file handles explicit captures, implicit captures, `this`, nested lambdas, VLA captures, packs, generic lambdas, and NSDMI-hosted lambdas.
- The proxy mechanism is subtle: it relies on artificial locals with `DECL_VALUE_EXPR`, statement-list insertion order, and local specialization tables. Any mismatch can break lookup, debug info, or template instantiation behavior.
- ABI stability matters. Scope/discriminator recording and conversion operator synthesis directly affect mangled names and generated closure interfaces.
- Some code paths intentionally defer decisions until overload resolution or instantiation time, which increases the chance of phase-order bugs between parsing, substitution, and final lowering.
- `prune_lambda_captures` mutates several linked lists and block variable chains late in processing; mistakes there can silently desynchronize closure fields from body bindings.

## Test/Build Signals
- The file contains direct references to standard defect reports and papers (`CWG2561`, `P2036`) plus multiple PR comments, indicating behavior is covered by conformance/regression tests keyed to exact semantic corner cases.
- ABI-version warnings in `record_lambda_scope` and `prune_lambda_captures` show that test coverage likely includes mangling comparisons and `-Wabi` diagnostics across GCC ABI versions.
- Warning and extension diagnostics for deprecated implicit `this` capture, structured binding capture pre-C++20, and invalid reference captures imply diagnostic tests are an important signal.
- Because the file synthesizes real functions/methods and thunks, successful validation likely requires both front-end tree-shape checks and runtime/codegen tests for lambda invocation and conversion behavior.

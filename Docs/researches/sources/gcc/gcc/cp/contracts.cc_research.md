# Research: sources/gcc/gcc/cp/contracts.cc

## Purpose

`contracts.cc` implements GCC's C++26 contracts frontend support. It covers the full lifecycle of contract handling: validating and storing parsed contract specifiers on declarations, injecting precondition/postcondition checks into function bodies or outlined helper functions, creating caller-side wrapper functions when requested, and lowering contract assertions into concrete control flow plus violation-handler/termination calls during genericization.

## Important APIs/Data Structures

The central declaration-side state is stored in `contract_decl_map`, a `hash_map<tree, contract_decl>` that preserves the first declaration's contract specifiers and source note location so redeclarations can be checked even though GCC merges declarations destructively.

Function-level contract attachment is exposed through `set_fn_contract_specifiers`, `update_fn_contract_specifiers`, `get_fn_contract_specifiers`, `remove_decl_with_fn_contracts_specifiers`, `remove_fn_contract_specifiers`, `check_redecl_contract`, and `update_contract_arguments`. These APIs let surrounding declaration logic store, compare, remap, and delete contract lists.

Outlined and wrapper functions are tracked through several `hash_map<tree, tree>` tables:

- `decl_pre_fn` and `decl_post_fn` map a guarded function to its pre/post helper.
- `orig_from_outlined` maps an outlined helper back to the original function.
- `decl_wrapper_fn` and `decl_for_wrapper` do the same for caller-side wrapper functions.

Important builder and emission entry points include `grok_contract`, `finish_contract_condition`, `finish_contract_specifier`, `update_late_contract`, `start_function_contracts`, `maybe_apply_function_contracts`, `finish_function_outlined_contracts`, `maybe_contract_wrap_call`, `emit_contract_wrapper_func`, `build_contract_check`, `maybe_emit_violation_handler_wrappers`, and `init_contracts`.

Runtime-facing support is represented by enums and handler construction utilities shared with `contracts.h`: evaluation semantics are interpreted through `get_evaluation_semantic`, contract kind through `get_contract_assertion_kind`, and violation objects are materialized with `build_contract_violation_ctor` and `build_contract_violation_constant`.

## Control Flow

The file is explicitly organized in three phases, matching the design comment at the top.

Phase 1 is parse-time semantic handling. `grok_contract` builds `ASSERTION_STMT`, `PRECONDITION_STMT`, or `POSTCONDITION_STMT` nodes from parser output, preserving condition text as a comment string when possible. `finish_contract_condition` wraps raw expressions with locations when needed and converts non-dependent conditions to `bool`. Postcondition result placeholders are created with `make_postcondition_variable`, checked with `check_postcondition_result`, and finalized later by `rebuild_postconditions` once a concrete return type exists. Redeclaration rules are enforced by `check_redecl_contract`, `match_contract_specifiers`, and `mismatched_contracts_p`, while `update_contract_arguments` and `remap_contract` rewrite stored conditions when merged declarations rename parameters.

Phase 2 emits contract AST into function bodies. `start_function_contracts` performs early validation such as postcondition-result shadowing and builds outlined pre/post helper declarations when outlining is enabled. `maybe_apply_function_contracts` rewrites the function body to prepend preconditions and attach postconditions, using either direct in-body contract statements or calls to outlined helpers. If postconditions exist, the original body is wrapped in `TRY_FINALLY_EXPR`, and potentially-throwing functions receive an `EH_ELSE_EXPR` path so normal returns execute postconditions while exception propagation skips them.

Phase 2 also covers client-side wrapping. `maybe_contract_wrap_call` decides whether a direct call should be replaced by a synthesized wrapper call based on the active contract set and `flag_contract_client_check`. Wrapper declarations are created by `build_contract_wrapper_function`, and `emit_contract_wrapper_func` later traverses pending wrappers to emit actual definitions that call the original function while carrying copied/remapped contracts.

Phase 3 is lowering and runtime plumbing. `finish_function_outlined_contracts` emits the bodies of outlined pre/post helper functions after the guarded function is complete. During genericization, `build_contract_check` converts a contract AST node into a `BIND_EXPR` containing the actual check, optional try/catch around condition evaluation, violation object construction, handler calls, observable checkpoints, and termination calls according to the evaluation semantic. `maybe_emit_violation_handler_wrappers` emits TU-local helper functions that centralize the "call handler then maybe terminate" logic, while `declare_handle_contract_violation`, `declare_terminate_wrapper`, and `build_terminate_wrapper` lazily create the runtime entry points they need.

## Dependencies

`contracts.cc` depends on the GCC C++ frontend tree and declaration machinery through `cp-tree.h`, `tree.h`, `tree-inline.h`, `attribs.h`, `stor-layout.h`, `cgraph.h`, and related headers. It uses generic expression-building helpers such as `build_call_n`, `finish_expr_stmt`, `begin_if_stmt`, `begin_try_block`, `finish_handler_sequence`, and the function parsing/finishing pipeline including `start_preparsed_function`, `finish_function_body`, and `expand_or_defer_fn`.

It also depends directly on the local contract interface in `contracts.h`, on diagnostics and source text extraction through `diagnostic.h` and `output.h`, and on command-line/build flags through `options.h` and `opts.h`. The implementation assumes cooperation with name lookup, namespaces, and standard library shims when synthesizing `std::source_location`, `std::contracts::contract_violation`, and `handle_contract_violation`.

## Integration Points

This file integrates with the parser and declaration-merging code through `grok_contract`, `finish_contract_specifier`, `update_late_contract`, and the declaration-side storage APIs. That is where parsed `pre`, `post`, and `contract_assert` constructs become durable frontend state.

It integrates with function finishing through `start_function_contracts`, `maybe_apply_function_contracts`, and `finish_function_outlined_contracts`. Those hooks let the frontend splice contract checks into definitions after parsing but before genericization or final expansion.

It also integrates with call building and genericization. `maybe_contract_wrap_call` is a call-site hook for client-side checking, and `build_contract_check` is the genericization hook that turns contract statements into lower-level control flow. The TU-local violation wrappers connect the frontend-generated AST to the runtime ABI surface represented by `handle_contract_violation`, `std::terminate`, and layout-compatible contract violation/source-location objects.

## Risks

The file maintains side maps instead of storing all state directly on every `FUNCTION_DECL`. That keeps trees smaller but makes correctness depend on careful synchronization across redeclarations, clones, wrappers, and outlined helpers. Missed updates would likely surface as mismatched diagnostics, stale parameter references, or lost contracts on merged declarations.

Contracts interact with several hard frontend cases: deferred parsing inside class scope, deduced return types, constructors/destructors, lambdas, virtual/member functions, and exception specifications. The code has targeted handling for many of these, which indicates the feature surface is fragile and easy to regress.

Lowering has ABI sensitivity. The synthesized `contract_violation` and source-location layout must stay compatible with the standard library side. The comments in `get_contract_violation_fields` and the explicit field ordering show that changes here can silently break runtime interoperability even if the frontend still compiles.

There is also a semantic risk around optimization and code motion. Flags such as `flag_contract_disable_optimized_checks` and `flag_contracts_conservative_ipa` exist because aggressive optimization or IPA can otherwise erase or reorder checks in ways that change the intended contract behavior.

## Test/Build Signals

The file contains many `gcc_assert`, `gcc_checking_assert`, and `gcc_unreachable` guards over evaluation semantics, wrapper state, deferred parsing state, and synthesized declaration invariants. A GCC checking build is likely important for validating this feature.

`init_contracts()` eagerly initializes termination support and the builtin contract violation type, which is a clear frontend initialization hook. The unit also ends with `#include "gt-cp-contracts.h"`, confirming it relies on GTY-generated metadata for its persistent maps and tree references.

There are several explicit flag-controlled paths that are useful build/test signals: `flag_contracts`, `flag_contracts_definition_check`, `flag_contract_checks_outlined`, `flag_contract_client_check`, `flag_contract_disable_optimized_checks`, `flag_contracts_conservative_ipa`, and `flag_exceptions`. Any test coverage for this file needs to exercise those switches because they materially change AST emission and lowering behavior.

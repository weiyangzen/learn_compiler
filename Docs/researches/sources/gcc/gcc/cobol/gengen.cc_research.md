# Research: sources/gcc/gcc/cobol/gengen.cc

## Purpose
`gengen.cc` implements the COBOL front end’s GENERIC construction substrate. It owns translation-unit state, function/context stacks, declaration emission, type/assignment helpers, control-flow builders, call builders, memory/runtime helper wrappers, and final handoff to GCC. Higher-level parser APIs depend on this file to turn semantic actions into valid GCC `tree` graphs.

## Important APIs/Data Structures
- Global cached nodes such as `char_nodes`, `bool_true_node`, `size_t_zero_node`, pointer types, and size constants provide reusable GENERIC atoms.
- `gg_trans_unit` stores the active file state and is the anchor for file-scope declarations and the function stack.
- `gg_build_translation_unit` creates the `translation_unit_decl` and its root `BLOCK`.
- `gg_append_var_decl` and `gg_append_statement` are the core sinks that attach declarations and executable expressions to the correct block or statement list.
- Variable management centers on `gg_declare_variable`, `gg_define_from_declaration`, and many typed wrappers. Scope handling uses `gg_variable_scope_t` and special casing for translation-unit-scope storage plus a lookup map for file statics.
- Function lifecycle uses `gg_build_fn_decl`, `gg_define_function`, `gg_modify_function_type`, `gg_finalize_function`, and `gg_leaving_the_source_code_file`.
- Context and statement-list management uses `gg_push_context`, `gg_pop_context`, `gg_record_statement_list_start`, and `gg_record_statement_list_finish`.
- Control-flow helpers include `gg_build_relational_expression`, `gg_build_logical_expression`, `gg_if`, `gg_while`, `gg_create_true_false_statement_lists`, and `gg_create_goto_pair`.
- Runtime/builtin wrappers include `gg_call`, `gg_call_expr`, `gg_printf`, `gg_fprintf`, `gg_malloc`, `gg_realloc`, `gg_free`, `gg_mem*`, `gg_strlen`, `gg_open`, and `gg_close`.

## Control Flow
The file follows the same lifecycle as a compilation unit. `gg_build_translation_unit` initializes file scope. Each COBOL program/function enters through `gg_define_function`, which creates or reuses a `FUNCTION_DECL`, configures flags based on top-level versus nested visibility, allocates GCC’s internal function structure, pushes a new `gg_function_t`, and opens the first context with `gg_push_context`.

Within a function, code generation is append-only. Declarations are chained into the active block, and executable trees are appended to the active statement list. `gg_push_context`/`gg_pop_context` manage nested lexical scopes by creating `BLOCK` plus `BIND_EXPR` pairs, while `gg_if` and `gg_while` build nested statement lists without necessarily creating a new lexical variable context. Control-flow construction relies on explicit stacks in `gg_function_t`, not implicit recursion.

Function completion is intentionally deferred. `gg_finalize_function` pops the final context, records the finished `FUNCTION_DECL` in `finalized_function_decls`, dumps it, checks for residual context imbalance, and only then removes the function from the stack. `gg_leaving_the_source_code_file` later finalizes each recorded function through `cgraph_node::finalize_function`, allowing late resolution of function declaration details across the whole source file.

## Dependencies
- Heavy dependence on GCC internals: `tree`, `BLOCK`, `BIND_EXPR`, `COND_EXPR`, `FUNCTION_DECL`, `RESULT_DECL`, builtin declarations, gimplification expectations, and call graph finalization.
- Includes COBOL front-end helpers such as `util.h`, `cbldiag.h`, `symbols.h`, and `gengen.h`, plus libgcobol headers for runtime integration constants.
- Uses global parser-location helpers (`gg_token_location`, `current_token_location`) to stamp source locations on generated nodes.
- Depends on runtime entry points by name, for example `__gg__fprintf_stderr` and `__gg__module_name_pop`.

## Integration Points
- `genapi` implementation files call into this module for nearly every tree-building action.
- Arithmetic lowering in `genmath.cc` relies on `gg_assign`, variable-definition helpers, call helpers, indirect memory access, and IF macros backed by `gg_if`.
- File-scope data created here is exposed through `gg_trans_unit_var_decl` for later retrieval.
- Finalization through GCC’s call graph makes this file the transition point from front-end tree assembly to middle-end processing.

## Risks
- State correctness depends on strict stack balance. `statement_list_stack`, `bind_expr_stack`, and `context_count` must remain synchronized or finalization aborts.
- Many helpers intentionally enforce exact type matches, especially `gg_assign`; callers that rely on implicit conversions will fail hard at compile time.
- Variadic APIs with `NULL_TREE` terminators are error-prone and defended only by runtime sanity checks.
- Name handling is fragile in places: duplicate top-level names are renamed defensively, file-static naming is a workaround, and function identity caches are keyed by strings plus displayed type information.
- Control-flow comments acknowledge historical CFG explosions from indirect gotos; misuse of `gg_goto` can still reintroduce those costs.

## Test/Build Signals
- Built-in assertions and `cbl_internal_error` checks provide strong failure signals during generation when context, types, or argument counts are wrong.
- `dump_function(TDI_original, ...)` in `gg_finalize_function` is a useful build-time observability hook for inspecting generated trees.
- `gg_insert_into_assembler` is disabled under optimization because of `ASM_EXPR` issues, which is an explicit build-sensitivity signal.
- The deferred finalization strategy is a functional signal that the code expects whole-file parse completion before middle-end processing; tests should cover forward references, nested programs, translation-unit statics, and complex control-flow trees.

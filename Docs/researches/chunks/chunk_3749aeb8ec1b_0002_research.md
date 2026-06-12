# Chunk Research: chunk_3749aeb8ec1b_0002

Source path: `sources/gcc/gcc/cp/parser.cc`  
Line range: 8404-16424

## Scope Summary

This chunk covers a large middle section of the C++ parser. It starts inside the documentation for postfix expressions and then implements much of expression parsing, selected built-in expression forms, lambda parsing, statement parsing entry points, labels, compound statements, selection statements, conditions, and the start of iteration statements. The final line stops inside `cp_parser_iteration_statement` while parsing a `while` statement body.

The code is grammar-driven but heavily intertwined with GCC C++ semantic builders. Parser functions consume lexer tokens, manage tentative parses and recovery, maintain `cp_parser` state flags, build `tree`/`cp_expr` nodes, attach source ranges, issue diagnostics, and call semantic helpers such as `finish_call_expr`, `build_x_binary_op`, `start_decl`, and range-for lowering routines.

## APIs And Responsibilities

### Postfix, Unary, Cast, And Built-In Expressions

- `cp_parser_postfix_expression` parses C++ postfix forms including C++-style casts, `typeid`, functional casts, GNU compound literals, built-ins such as `__builtin_addressof`, `__builtin_shuffle`, `__builtin_convertvector`, `__builtin_bit_cast`, calls, subscripts, member access, and post-increment/decrement. It tracks `cp_id_kind`, ADL eligibility, `member_access_only_p`, `decltype_p`, constant-expression rejection, and source ranges.
- `cp_parser_parenthesized_expression_list_elt` and `cp_parser_parenthesized_expression_list` parse expression lists for calls, attributes, new-placement, and built-ins. They support braced lists, constant-expression mode, pack expansions, `#embed`, unevaluated strings, optional location wrappers, close-paren location reporting, and recovery to comma or close paren.
- `cp_parser_postfix_open_square_expression` parses subscript syntax, C++23 multidimensional subscript expression lists, `#embed` in subscript lists, braced subscripts, and OpenMP array sections. It routes to `grok_array_decl` or `grok_omp_array_section`.
- `cp_parser_postfix_dot_deref_expression` parses `.` and `->` member access, pseudo-destructor names, splice expressions, qualified member names, dependent object access, incomplete-type diagnostics, and `offsetof`-specific member designators.
- `cp_parser_unary_expression` handles `sizeof`, `alignof`, `__builtin_has_attribute`, `new`, `delete`, GNU `__extension__`, `__real__`, `__imag__`, transactions, `noexcept`, `co_await`, reflection, unary operators, prefix increment/decrement, and GNU label addresses.
- `cp_parser_cast_expression`, `cp_parser_tokens_start_cast_expression`, `get_cast_suggestion`, and `maybe_add_cast_fixit` implement C-style cast disambiguation with tentative parsing, cast-expression lookahead, old-style-cast diagnostics, and fix-it generation for C++-style casts.
- `cp_parser_has_attribute_expression`, `cp_parser_builtin_c23_va_start`, `cp_parser_builtin_offsetof`, and `cp_parser_trait` parse specialized built-in expressions and traits, each temporarily adjusting parser state for type definitions, unevaluated operands, constant-expression tracking, or template/dependent arguments.

### Expression Precedence And Assignment

- `cp_parser_binary_expression` implements precedence climbing with an explicit parser expression stack and `TOKEN_PRECEDENCE`. It handles pointer-to-member through logical-or precedence, fold-expression avoidance, overloaded operators, short-circuit warning suppression, `decltype` class temporary materialization, old `>>` compatibility warnings, `!` comparison warnings, xor-as-power warnings, no-top-level-fold construction, and source range assignment.
- `cp_parser_question_colon_clause`, `cp_parser_conditional_expression`, `cp_parser_assignment_expression`, `cp_parser_assignment_operator_opt`, `cp_parser_expression`, and `cp_parser_constant_expression` parse conditional, assignment, comma, and constant expressions. They enforce non-integral constant-expression restrictions, process GNU omitted-middle `?:`, route `throw` and `co_yield`, support `#embed` inside comma expressions, manage `decltype` class call materialization, and save/restore constant-expression parser flags.

### Reflection, New/Delete, And Lambdas

- `cp_parser_reflection_name` and `cp_parser_reflect_expression` implement experimental reflection parsing for `^^`, trying reflection-name, type-id, id-expression, and finally `^^::` for the global namespace. They depend on `flag_reflection` and produce `get_reflection` nodes.
- `cp_parser_new_expression`, `cp_parser_new_placement`, `cp_parser_new_type_id`, `cp_parser_new_declarator_opt`, `cp_parser_direct_new_declarator`, `cp_parser_new_initializer`, and `cp_parser_delete_expression` parse allocation/deallocation expressions. They distinguish placement from parenthesized type-id via tentative parsing, reject type definitions in new-type-id/type-id, diagnose parenthesized array bounds, validate array bounds, handle braced new-initializers, enforce `auto` initializer rules, and call `build_new` or `delete_sanity`.
- `cp_parser_lambda_expression`, `cp_parser_lambda_introducer`, `cp_parser_lambda_declarator_opt`, `make_dummy_lambda_op`, `maybe_add_dummy_lambda_op`, `remove_dummy_lambda_op`, and `cp_parser_lambda_body` build lambda expressions and closure call operators. The code handles capture defaults, explicit captures, `this`/`*this`, init-captures and pack captures, generic lambda template parameter lists, constraints, C++23 static/mutable and explicit object parameter rules, exception specs, trailing returns, contracts, dummy `operator()` creation for early capture proxies, body parsing, capture proxy cleanup, and final closure object construction.

### Statements, Labels, And OpenMP Attributes

- `add_debug_begin_stmt` emits `DEBUG_BEGIN_STMT` markers when debug marker statements are enabled.
- `cp_parser_handle_statement_omp_attributes` translates `[[omp::directive]]` statement attributes into an injected pragma lexer, validates sequencing of construct and standalone directives, rejects mixed pragma/attribute syntax, filters by `flag_openmp`/`flag_openmp_simd`, and marks the temporary lexer as `in_omp_attribute_pragma`.
- `cp_parser_handle_directive_omp_attributes` recognizes `omp::directive` declaration attributes for `declare simd` and `declare variant`, wires them into `parser->omp_declare_simd`, and removes invalid mixed syntax attributes.
- `cp_parser_statement` is the statement dispatcher. It handles leading attributes, labels, selection/iteration/jump/try/transaction/Objective-C++ statements, namespace alias declarations, OpenMP attribute pragmas, ordinary pragmas, declaration-vs-expression tentative parsing, fallthrough and assume statement attributes, debug markers, and dangling declaration/expression diagnostics.
- `attr_chainon`, `mangle_metadirective_region_label`, `cp_parser_label_for_labeled_statement`, `cp_parser_expression_statement`, `cp_parser_compound_statement`, `check_omp_intervening_code`, and `cp_parser_statement_seq_opt` provide label parsing, expression statement parsing, compound statement parsing, OpenMP loop intervening-code checks, and statement sequence scanning.

### Selection, Conditions, And Range-For Support

- `cp_parser_range_based_for_with_init_p` and `cp_parser_init_statement_p` perform lookahead for range-for init-statements and selection-statement init-statements.
- `cp_parser_selection_statement` parses `if`, `switch`, `if constexpr`, and `if consteval`. It manages init-statements, conditions, then/else clauses, discarded statements for non-selected `if constexpr` branches, `in_consteval_if_p`, duplicated-condition warning chains, dangling-else warnings, and switch statement state.
- `cp_parser_maybe_commit_to_declaration`, `cp_parser_check_condition_declarator`, and `cp_parser_condition` implement expression-vs-declaration condition disambiguation. They reject type definitions in conditions, parse condition declarations and C++26 structured bindings, validate that condition declarators are not functions or arrays, finish declarations, and otherwise fall back to expression parsing.
- `cp_parser_for`, `cp_parser_c_for`, `cp_hide_range_decl`, `cp_parser_range_for`, `build_range_temp`, `do_range_for_auto_deduction`, `warn_for_range_copy`, `cp_build_range_for_decls`, `cp_convert_range_for`, `cp_perform_range_for_lookup`, and `cp_range_for_member_function` parse and lower C-style and range-based `for` loops. They handle range-for init-statements, structured binding visibility hiding, template vs non-template lowering, `auto` deduction, `__range`/`__begin`/`__end` temporaries, member or ADL `begin`/`end` lookup, C++17 heterogeneous sentinel checks, and copy diagnostics for range loop variables.
- `cp_parser_iteration_statement` begins at the end of the chunk. The visible part validates the iteration keyword, records indentation and `parser->in_statement`, diagnoses loops in OpenMP intervening code, and starts the `while` case through condition parsing and `finish_while_stmt_cond`. The rest of the function is outside this chunk.

## Control Flow

Expression parsing flows from primary/postfix forms upward through unary, cast, binary, conditional, assignment, comma, and constant-expression routines. The postfix loop repeatedly consumes call, subscript, member, and post-inc/dec suffixes until the next token is not a postfix operator. Function calls may trigger ADL after parsing argument vectors, and member calls are later dispatched through `build_offset_ref_call_from_tree` or `finish_call_expr`.

Ambiguous constructs are resolved by tentative parsing. Functional casts vs primary expressions, type-id vs expression in `typeid`, pseudo-destructor vs member access, C-style cast vs parenthesized expression, declaration-statement vs expression-statement, and declaration-condition vs expression-condition all use `cp_parser_parse_tentatively`, `cp_parser_parse_definitely`, `cp_parser_abort_tentative_parse`, token save/rollback, or simulated errors.

Statement parsing first consumes optional attributes, then chooses by keyword/token. Labels tail-restart statement parsing after consuming the label. Unknown non-semicolon statements try declaration parsing first, and on failure reset back to the post-attribute token to parse an expression statement. Compound statements loop in `cp_parser_statement_seq_opt` until close brace, EOF, pragma EOL, or Objective-C `@end`.

Range-for lowering has a two-phase flow: parsing creates or recognizes the range declaration and range expression; non-template code is then converted into an ordinary `for` by constructing `__range`, `__begin`, and `__end`, emitting condition `__begin != __end`, increment `++__begin`, and initializing the user declaration from `*__begin`. Template code keeps a range-for statement but still attempts `auto` deduction when possible.

## Parser State And Mutable Context

This chunk saves and restores many fields on `cp_parser`: `type_definition_forbidden_message`, `type_definition_forbidden_message_arg`, `greater_than_is_operator_p`, `colon_corrects_to_scope_p`, `omp_array_section_p`, `integral_constant_expression_p`, `allow_non_integral_constant_expression_p`, `non_integral_constant_expression_p`, `scope`, `qualifying_scope`, `object_scope`, `context->object_type`, `local_variables_forbidden_p`, `in_function_body`, `num_template_parameter_lists`, `in_statement`, `in_switch_statement_p`, `fully_implicit_function_template_p`, `implicit_template_parms`, `implicit_template_scope`, `auto_is_implicit_function_template_parm_p`, `in_template_argument_list_p`, `in_declarator_p`, `omp_attrs_forbidden_p`, `omp_declare_simd`, `oacc_routine`, and `omp_for_parse_state`.

Global or thread-like state is also adjusted: `cp_unevaluated_operand`, `c_inhibit_evaluation_warnings`, `cp_noexcept_operand`, `processing_template_decl`, `processing_template_parmlist`, `in_discarded_stmt`, `in_consteval_if_p`, `in_expansion_stmt`, `function_depth`, OpenMP privatization clauses, access-check deferral, lambda scopes, and current binding levels.

Source locations are actively constructed with `make_location`, `protected_set_expr_location`, `SET_EXPR_LOCATION`, `maybe_add_location_wrapper`, and range start/finish accessors on `cp_expr`. Many semantic helpers do not reliably preserve locations, so this chunk often resets them after construction.

## Dependencies

The code depends on lexer/token APIs (`cp_lexer_peek_token`, `cp_lexer_consume_token`, `cp_lexer_nth_token_is`, token save/rollback, temporary lexer allocation), parser recovery helpers (`matching_parens`, `matching_braces`, skip-to-close functions), semantic builders (`finish_call_expr`, `build_x_binary_op`, `build_x_modify_expr`, `build_new`, `delete_sanity`, `finish_class_member_access_expr`, `finish_id_expression`, `cp_finish_decl`, `start_decl`, `begin_*_stmt`, `finish_*_stmt`), diagnostics (`error_at`, `warning_at`, `pedwarn`, `inform`, `gcc_rich_location`), template/dependent-expression predicates, and OpenMP directive categorization.

It also depends on language-version gates and feature flags: `cxx_dialect`, `flag_reflection`, `flag_concepts`, `flag_contracts`, `flag_openmp`, `flag_openmp_simd`, `warn_old_style_cast`, `warn_logical_not_paren`, `warn_xor_used_as_pow`, `warn_range_loop_construct`, `warn_duplicated_cond`, and Objective-C++ mode.

## Risks And Edge Cases

- The chunk is dense with tentative parsing. Incorrect commit/abort behavior can turn recoverable ambiguity into unrecoverable parse state corruption, especially for casts, declarations vs expressions, member pseudo-destructors, and statement attributes.
- `greater_than_is_operator_p` and `colon_corrects_to_scope_p` are context-sensitive. Missed restoration can misparse template argument lists, comparisons, OpenMP array sections, or `?:`/scope diagnostics in later parser code.
- Constant-expression state is manually saved and restored in several paths. Leaks can either reject valid expressions or suppress diagnostics for forbidden operators such as calls, assignments, comma, new/delete, member access, or array refs.
- Location handling is fragile because several builders do not honor supplied locations. The code compensates by setting ranges after construction; future edits must preserve those source ranges for diagnostics and fix-its.
- Lambda parsing temporarily rewrites parser state, template state, access checks, function context, OpenMP state, and binding scopes. Early returns on errors must still avoid leaving stale capture proxies, dummy call operators, or parser flags behind.
- OpenMP attribute handling injects a new lexer. Ownership and `orphan_p` behavior in `cp_parser_statement` are subtle; leaks or destruction at the wrong time would affect subsequent statement parsing.
- Range-for lowering has separate template and non-template paths. Differences in `auto` deduction, structured binding handling, ADL lookup, and heterogeneous begin/end checks can cause template instantiation behavior to diverge from immediate parsing.
- The requested range starts in the middle of a comment and ends inside `cp_parser_iteration_statement`, so both boundaries require adjacent chunks to understand complete comment/function context.

## Unresolved Cross-Chunk References

- The beginning of the postfix-expression grammar comment and earlier expression helpers are before line 8404.
- Primary-expression parsing, id-expression parsing, declarator parsing, type-id parsing, initializer parsing, transaction parsing, coroutine yield/return parsing, pragma parsing, jump statements, try blocks, Objective-C++ statements, and many semantic `finish_*` routines are called here but implemented elsewhere.
- `cp_parser_iteration_statement` continues after line 16424 with the rest of `while`, `do`, `for`, and related loop statement handling.
- Range-for support depends on later or external helpers for `cp_parser_init_statement`, `cp_parser_implicitly_scoped_statement`, `cp_parser_already_scoped_statement`, `cp_parser_omp_loop_nest`, and OpenMP canonical-loop detection.
- Lambda parsing calls helpers outside this slice, including capture member registration, lambda scope discrimination, start/finish lambda function operations, late contract parsing, and final closure conversion details.
- Reflection and splice-expression behavior depends on feature-specific helpers outside this chunk, including `get_reflection`, `cp_parser_splice_expression`, and reflection semantic validation.

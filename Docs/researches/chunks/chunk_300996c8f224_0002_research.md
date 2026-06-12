# Chunk Research: chunk_300996c8f224_0002

Source path: `sources/gcc/gcc/c/c-parser.cc`  
Line range: 8271-16733

## Scope

This chunk covers the C parser's statement parsing, most expression parsing, Objective-C parser support, generic pragma dispatch, the pragma lexer bridge, and the first OpenACC/OpenMP clause helpers. It starts immediately after label parsing and ends just before the general OpenMP variable-list parser.

## APIs And Entry Points

Statement parsing APIs in this chunk:

- `c_parser_statement` initializes label/attribute state, captures optional post-label location, clears `parser->omp_attrs_forbidden_p`, and delegates to `c_parser_statement_after_labels`.
- `c_parser_bc_name` parses optional named `break` / `continue` labels and validates them through `c_finish_bc_name`.
- `c_parser_statement_after_labels` is the central non-label statement dispatcher. It handles compound statements, keywords, null statements, close-delimiter recovery, statement pragmas, and expression statements.
- `c_parser_condition`, `c_parser_paren_condition`, `c_parser_selection_header`, and `c_parser_paren_selection_header` parse controlling expressions, including C2Y selection declarations.
- `c_parser_c99_block_statement`, `c_parser_if_body`, `c_parser_else_body`, `c_parser_if_statement`, `c_parser_switch_statement`, `c_parser_while_statement`, `c_parser_do_statement`, and `c_parser_for_statement` build structured statement nodes and associated compound scopes.
- `c_parser_asm_statement`, `c_parser_asm_operands`, `c_parser_asm_clobbers`, and `c_parser_asm_goto_operands` parse GNU extended asm syntax.

Expression parsing APIs in this chunk:

- `c_parser_string_literal` parses adjacent string literal tokens, performs charset interpretation, records concatenation locations, assigns string array types, and marks `parser->seen_string_literal`.
- `c_parser_expr_no_commas`, `c_parser_conditional_expression`, `c_parser_binary_expression`, `c_parser_compound_literal_scspecs`, `c_parser_cast_expression`, and `c_parser_unary_expression` implement assignment, conditional, binary, cast, and unary grammar layers.
- `c_parser_sizeof_or_countof_expression`, `c_parser_alignof_expression`, `c_parser_maxof_or_minof_expression`, and `c_parser_has_attribute_expression` parse special unary/builtin operators and maintain evaluation-warning suppression state.
- `c_parser_get_builtin_args`, `c_parser_generic_selection`, `check_tgmath_function`, `c_parser_predefined_identifier`, `has_counted_by_object`, `get_counted_by_ref`, `c_parser_postfix_expression`, `c_parser_postfix_expression_after_paren_type`, `sizeof_ptr_memacc_comptypes`, `warn_for_abs`, `c_parser_postfix_expression_after_primary`, `c_parser_expression`, `c_parser_expression_conv`, `c_parser_check_literal_zero`, and `c_parser_expr_list` cover primary/postfix parsing, builtin lowering, argument vectors, generic selections, and diagnostics.

Objective-C APIs in this chunk:

- `c_parser_objc_class_definition`, `c_parser_objc_class_instance_variables`, `c_parser_objc_class_declaration`, `c_parser_objc_alias_declaration`, and `c_parser_objc_protocol_definition` parse ObjC type-level forms.
- `c_parser_objc_method_type`, `c_parser_objc_method_definition`, `c_parser_objc_methodprotolist`, `c_parser_objc_methodproto`, `c_parser_objc_maybe_method_attributes`, `c_parser_objc_method_decl`, and `c_parser_objc_type_name` parse method signatures, attributes, qualifiers, and method bodies.
- `c_parser_objc_protocol_refs`, `c_parser_objc_try_catch_finally_statement`, `c_parser_objc_synchronized_statement`, `c_parser_objc_selector`, `c_parser_objc_selector_arg`, `c_parser_objc_receiver`, `c_parser_objc_message_args`, `c_parser_objc_keywordexpr`, and `c_parser_objc_diagnose_bad_element_prefix` support protocol lists, exception/synchronization statements, selectors, message sends, and prefix validation.
- `c_parser_objc_at_property_declaration`, `c_parser_objc_at_synthesize_declaration`, and `c_parser_objc_at_dynamic_declaration` parse ObjC property-related declarations.

Pragma and early OpenACC/OpenMP APIs in this chunk:

- `c_parse_pragma_ivdep`, `c_parse_pragma_novector`, and `c_parser_pragma_unroll` parse GCC loop-control pragmas.
- `c_parser_pragma` dispatches OpenACC, OpenMP, GCC, and externally registered pragmas according to `pragma_context`.
- `pragma_lex`, `pragma_lex_discard_to_eol`, and `c_parser_pragma_pch_preprocess` expose parser-backed lexing to pragma handlers.
- `c_parser_omp_clause_name` maps tokens to `pragma_omp_clause` enum values for many OpenMP/OpenACC clause names.
- `check_no_duplicate_clause` reports duplicate OpenMP clauses.
- `c_parser_oacc_wait_list` parses OpenACC wait argument lists into `OMP_CLAUSE_WAIT` nodes.

## Control Flow

The statement parser enters through `c_parser_statement`, where already-parsed labels and attributes are collected by earlier helpers. `c_parser_statement_after_labels` performs a token-kind switch. Keyword cases delegate to specific parsers for `if`, `switch`, loops, `goto`, `break`, `continue`, `return`, GNU `asm`, transactional memory, Objective-C `@throw` / `@try` / `@synchronized`, and statement attributes. Non-keyword defaults become expression statements followed by semicolon recovery.

`if` and loop parsing consistently wrap bodies in compound statements under C99 rules, track indentation metadata, and call warning helpers for misleading indentation, dangling `else`, empty bodies, and multi-statement macros. `if` parsing may build and propagate a duplicated-condition chain across `else if` sequences. `switch`, `while`, `do`, and `for` integrate named statement support through `c_get_loop_names`, `C_DECL_LOOP_SWITCH_NAME_VALID`, `C_DECL_LOOP_SWITCH_NAME_USED`, and `c_release_loop_names`.

Loop parsing receives loop annotations from `#pragma GCC ivdep`, `#pragma GCC unroll`, and `#pragma GCC novector`. The pragma dispatcher consumes one or more adjacent loop pragmas, then requires a following `for`, `while`, or `do` statement and passes the accumulated flags into the relevant loop parser. Loop parsers convert these flags into `ANNOTATE_EXPR` wrappers around loop conditions.

The `for` parser also handles Objective-C fast enumeration. It temporarily sets `parser->objc_could_be_foreach_context`, detects `in` after either a declaration or expression initializer, creates artificial break/continue labels for ObjC foreach lowering, sets `in_statement = IN_OBJC_FOREACH`, and calls `objc_finish_foreach_loop`.

GNU asm parsing consumes qualifiers, validates duplicates, parses the string literal, then parses up to three or four colon-delimited operand sections depending on `goto`. It builds operand/clobber/label trees and emits a `build_asm_stmt` around `build_asm_expr`.

Expression parsing follows the usual recursive-descent precedence structure. Assignment parsing calls conditional parsing, then recurses on the RHS for right-associative assignments. Conditional parsing handles GNU omitted-middle `?:`, evaluation-warning inhibition for known branches, and a special OpenMP atomic compare/capture path. Binary parsing uses an explicit operator-precedence stack and a `POP` macro that applies short-circuit warning-state adjustments, `sizeof` division diagnostics, lvalue-to-rvalue conversions, and OpenMP atomic expression recognition before calling `parser_build_binary_op`.

Postfix expression parsing is the largest control-flow hub in the chunk. `c_parser_postfix_expression` parses primaries including literals, identifiers, statement expressions, builtin forms, Objective-C forms, C23 `nullptr` / `true` / `false`, and `_Generic`; then `c_parser_postfix_expression_after_primary` chains array references, function calls, component references, pointer component references, postincrement, and postdecrement.

Builtin handling in `c_parser_postfix_expression` includes `__builtin_va_arg`, C23 `va_start`, `__builtin_offsetof`, `__builtin_choose_expr`, `__builtin_types_compatible_p`, `__builtin_tgmath`, `__builtin_call_with_static_chain`, `__builtin_complex`, `__builtin_counted_by_ref`, vector shuffle/convert builtins, `__builtin_assoc_barrier`, and `__builtin_stdc_*` bit operations. Many branches parse arguments through `c_parser_get_builtin_args` and then lower directly to middle-end trees or calls to explicit builtin declarations.

Objective-C parsing is interleaved in both statement/expression paths and in its own declaration section. Class/protocol parsers handle `@interface`, `@implementation`, categories/extensions, protocol refs, ivar braces, method prototype lists, and `@end`. Method parsing builds selector/keyed parameter chains and optional C parameter lists. Message parsing handles `[ receiver selector:expr ... ]` through receiver and argument helpers.

`c_parser_pragma` dispatches by `pragma_kind`. It enforces file-scope or compound-statement context where required, rejects executable OpenMP directives in OpenMP intervening code, routes known OpenACC/OpenMP directives to specialized parsers defined elsewhere, treats most construct pragmas as statement constructs, and falls back to registered pragma handlers through `c_invoke_pragma_handler`.

## State And Side Effects

Parser state mutated in this chunk includes:

- `parser->in_if_block`, used while parsing `if` bodies and restored afterward.
- `parser->omp_attrs_forbidden_p`, cleared at normal statement entry.
- `parser->omp_for_parse_state`, checked in statement, loop, call, and pragma paths to reject loops, OpenMP runtime calls, and executable OpenMP directives in intervening OpenMP loop code; failures set `fail = true`.
- `parser->objc_could_be_foreach_context`, `parser->objc_pq_context`, and `parser->objc_property_attr_context`, used to alter token classification and ObjC parsing rules.
- `parser->translate_strings_p`, temporarily restored around `__builtin_has_attribute` attribute parsing.
- `parser->seen_string_literal` and `parser->lex_joined_string`, set by string literal and PCH pragma parsing.
- `parser->error`, used for syntax recovery and intentionally set before `c_parser_skip_to_pragma_eol` after invoking generic pragma handlers.

Global parser/compiler state used or changed includes:

- `in_statement`, set to `IN_SWITCH_STMT`, `IN_ITERATION_STMT`, `IN_OBJC_FOREACH`, and `IN_NAMED_STMT` combinations around structured statements.
- `objc_foreach_break_label` and `objc_foreach_continue_label`, saved and restored while parsing ObjC fast enumeration.
- `c_inhibit_evaluation_warnings`, `in_sizeof`, `in_countof`, `in_alignof`, `in_typeof`, and `in_generic`, which suppress or scope diagnostics while parsing unevaluated contexts.
- `c_omp_array_section_p`, temporarily disabled in expression-list and conditional paths and used to parse OpenMP array sections in postfix `[]`.
- `c_in_omp_for` and `force_folding_builtin_constant_p`, temporarily overridden in expression parsing.
- `input_location`, set from pragma token locations before dispatch.
- `the_parser`, accessed by `pragma_lex` and `pragma_lex_discard_to_eol`.

Tree-building side effects are broad. The chunk calls front-end semantic builders such as `add_stmt`, `c_finish_if_stmt`, `c_start_switch`, `c_finish_switch`, `build_stmt`, `c_finish_return`, `c_finish_goto_label`, `c_finish_bc_stmt`, `build_modify_expr`, `build_conditional_expr`, `parser_build_binary_op`, `parser_build_unary_op`, `build_component_ref`, `build_array_ref`, `c_build_function_call_vec`, `build_compound_literal`, `objc_*` builders, and OpenMP clause builders.

Diagnostic side effects include pedwarns for nonstandard C features, syntax errors, ObjC misuse, builtin argument validation, absolute-value misuse, `sizeof` pointer/array issues, calloc/memset argument warnings, OpenMP intervening-code errors, and pragma-context errors.

## Dependencies

This chunk depends heavily on earlier parser infrastructure in the same file:

- Token lookahead and consumption: `c_parser_peek_token`, `c_parser_peek_2nd_token`, `c_parser_next_token_is`, `c_parser_next_token_is_keyword`, `c_parser_consume_token`, `c_parser_consume_pragma`, and skip/recovery helpers.
- Label and attribute helpers preceding this chunk: `get_before_labels`, `c_parser_all_labels`, `c_parser_handle_musttail`, `c_parser_gnu_attributes`, `attribute_fallthrough_p`, `handle_assume_attribute`, and label mangling for OpenMP metadirectives.
- Declaration/type parsing from earlier sections: `c_parser_declaration_or_fndef`, `c_parser_type_name`, `c_parser_parameter_declaration`, `c_parser_struct_declaration`, `c_parser_braced_init`, `c_parser_compound_statement`, and `c_parser_compound_statement_nostart`.
- RAII matching helpers such as `matching_parens`.

It also depends on GCC C front-end and common infrastructure:

- Tree and type APIs: `tree`, `TREE_CODE`, `TREE_TYPE`, `build*`, `fold*`, `comptypes`, `TYPE_MAIN_VARIANT`, `INTEGRAL_TYPE_P`, `SCALAR_FLOAT_TYPE_P`, `FUNCTION_POINTER_TYPE_P`, `C_TYPE_VARIABLE_SIZE`, and `C_MAYBE_CONST_EXPR`.
- Diagnostic APIs: `error_at`, `warning_at`, `pedwarn`, `pedwarn_c90`, `pedwarn_c99`, `pedwarn_c11`, `pedwarn_c23`, `inform`, and option variables such as `warn_sequence_point`, `warn_duplicated_cond`, `warn_sizeof_pointer_memaccess`, and `warn_absolute_value`.
- ObjC front-end APIs: `objc_start_class_interface`, `objc_start_method_definition`, `objc_build_message_expr`, `objc_add_property_declaration`, and related ObjC builder/state functions.
- OpenMP/OpenACC APIs: pragma enums, `c_omp_directives` classification referenced by comments, `omp_runtime_api_call`, `build_omp_clause`, `OMP_CLAUSE_*` macros, and many directive parsers declared earlier but defined later.
- Lexer/libcpp APIs: `cpp_interpret_string`, `cpp_interpret_string_notranslate`, `cpp_string`, `RAW_DATA_*`, `CPP_*` token kinds, and pragma handler integration.

## Risks And Edge Cases

- Statement parsing has many error-recovery paths that intentionally consume close delimiters or skip to semicolons. Small changes can create infinite loops or consume too much input after syntax errors.
- `stmt` may remain `NULL_TREE` for several valid paths; location setting relies on tree macros tolerating the cases documented in comments. Changes to statement builders could affect this assumption.
- `parser->in_if_block`, `in_statement`, ObjC foreach labels, evaluation-warning counters, and OpenMP array-section state are manually saved and restored. Early returns or new branches risk leaking parser/global state.
- C2Y selection declarations, simple declarations with initializers, and explicit cast detection in `switch` are subtle grammar additions; they depend on lookahead helpers defined outside this chunk.
- OpenMP intervening-code restrictions are enforced across loops, runtime function calls, and pragma dispatch. A new parser path that builds executable code without checking `parser->omp_for_parse_state` could violate OpenMP constraints.
- The `c_parser_binary_expression` `POP` macro combines precedence handling with diagnostics and OpenMP atomic recognition. It is dense and sensitive to stack index, next-token, and lvalue-conversion ordering.
- Builtin parsing in `c_parser_postfix_expression` embeds semantic lowering logic in parser code. The `__builtin_tgmath` and `__builtin_stdc_*` branches have extensive type validation and special cases for decimal, complex, `_BitInt`, sanitizer instrumentation, and warning suppression.
- `c_parser_string_literal` uses obstacks only for multi-token strings and records concatenation locations via `g_string_concat_db`; errors return empty string constants instead of `error_mark_node` because callers generally cannot handle error nodes there.
- ObjC parsing accepts several keyword tokens as selectors and toggles parser contexts for protocol qualifiers and property attributes. Token classification changes outside this chunk could affect selector parsing and property diagnostics.
- `c_parser_pragma` uses `goto` labels for shared context-error handling. Return values are meaningful to callers: `true` means a statement-like pragma was parsed, while `false` often means the caller should continue or restart parsing.
- `pragma_lex` converts keywords to names and parses strings through `c_parser_string_literal` with translation disabled. Pragma handlers therefore observe a transformed token stream rather than raw lexer output.

## Unresolved Cross-Chunk References

- The chunk starts after `c_parser_label`, `mangle_metadirective_region_label`, `c_parser_all_labels`, `get_before_labels`, and statement OpenMP attribute handling; this report only sees their consumers.
- Many semantic builders and validators are declared or defined outside this chunk, including declaration parsing, compound-statement parsing, initializer parsing, type parsing, ObjC builders, OpenMP directive parsers, and tree construction helpers.
- `c_parser_pragma` dispatches to many functions outside the line range: `c_parser_oacc_declare`, `c_parser_oacc_enter_exit_data`, `c_parser_oacc_update`, `c_parser_omp_construct`, `c_parser_omp_target`, `c_parser_omp_declare`, `c_parser_omp_requires`, `c_parser_omp_allocate`, `c_parser_omp_assumes`, `c_parser_omp_metadirective`, `c_parser_omp_error`, `c_parser_omp_ordered`, and others.
- The OpenACC/OpenMP clause parsing section begins here with `c_parser_omp_clause_name`, duplicate checking, and wait-list parsing, but the general variable-list parser and most individual clause parsers are in the following chunk.
- The full behavior of named loops/switches depends on earlier/later code around `c_get_loop_names`, `C_DECL_LOOP_SWITCH_NAME_*`, `SWITCH_STMT_NAME`, and `SWITCH_STMT_NO_BREAK_P`.
- The parser file continues after this chunk with substantial OpenMP/OpenACC directive and clause parsing, transactional memory parsing, final file parsing entry points, and RTL body parsing.

# Research: sources/gcc/gcc/c/c-parser.cc

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_7251f70b35cd_0001: lines 1-8270
- chunk_300996c8f224_0002: lines 8271-16733
- chunk_8c6c3832b704_0003: lines 16734-25821
- chunk_ba11ecfb56fe_0004: lines 25822-31417

## Synthesized Findings

### chunk_7251f70b35cd_0001 lines 1-8270

# Chunk Research: chunk_7251f70b35cd_0001

Source path: `sources/gcc/gcc/c/c-parser.cc`
Line range: 1-8270

## Scope

This chunk is the front half of GCC's C and Objective-C recursive-descent parser implementation. It establishes parser state, token lookahead and reclassification, error recovery helpers, declaration/type/declarator parsing, GNU and standard attribute parsing, initializer parsing, compound-statement parsing, OpenMP attribute-to-pragma bridging, and label parsing. Later statement, expression, Objective-C, pragma, OpenMP/OpenACC, transactional-memory, and file-entry implementations are mostly forward-declared or called but not fully present in this range.

## APIs And Entry Points

- `set_c_expr_source_range(c_expr *, location_t, location_t)` and `set_c_expr_source_range(c_expr *, source_range)` update both the `c_expr` range and the wrapped tree node range when present.
- `c_parse_init()` installs reserved-word identifiers into `ridpointers`, honoring dialect flags (`flag_isoc99`, `flag_isoc23`, `flag_no_asm`, Objective-C mode, OpenMP) and creating `__intN` spellings.
- Parser-state accessors exported in this chunk include `c_parser_tokens_buf`, `c_parser_error(c_parser *)`, `c_parser_set_error`, `c_parser_peek_token`, `c_parser_peek_2nd_token`, `c_parser_peek_nth_token`, `c_parser_peek_nth_token_raw`, `c_parser_consume_token`, `c_keyword_starts_typename`, `c_token_starts_typename`, `c_parser_next_token_starts_declspecs`, and `c_parser_next_tokens_start_declaration`.
- Main parsing implementations in this range include `c_parser_translation_unit`, `c_parser_external_declaration`, `c_parser_declaration_or_fndef`, `c_parser_asm_definition`, static assertions, `c_parser_declspecs`, enum/struct/union/typeof/alignas parsing, declarators and parameters, GNU attributes, C23 standard attributes, type names, initializers, compound statements, OpenMP attribute handling helpers, and labels.
- The analyzer hook `ana::c_translation_unit` implements lookup callbacks for named integer constants, record types, and global variables, including a small macro lexer for single-token numeric macros.

## Parser State

- `struct c_parser` holds a small lookahead buffer (`tokens_buf[4]`), an alternate token pointer for prelexed or injected streams, raw Objective-C lookahead tokens, and many context flags: recovery state, pragma state, `if` block context, joined-string lexing, translation of strings, Objective-C keyword contexts, transaction nesting, string-literal recovery hinting, OpenMP attribute forbiddance, and OpenMP/OpenACC parse side state.
- `the_parser` is the file-global parser instance pointer, declared here but initialized/used beyond this chunk.
- `incomplete_record_decls` accumulates static declarations with incomplete struct/union/enum type so `c_parser_translation_unit` can diagnose still-incomplete storage size after the translation unit is parsed.
- OpenMP state in this chunk includes `omp_attribute_pragma_state` for temporarily replacing the token stream with synthetic pragma tokens, `omp_begin_declare_variant_map_entry` and `omp_begin_declare_variant_map` for deferred declare-variant base lookup, `omp_for_parse_data` for canonical loop-nest parsing, and `omp_metadirective_parse_data` for label uniquing in reparsed metadirective alternatives.
- Objective-C foreach labels and OpenACC routine parse data are declared as chunk-local state.

## Lexing And Lookahead

- `c_lex_one_token` wraps `c_lex_with_flags`, records token kind/value/location/flags, and performs C-specific reclassification. Reserved words become `CPP_KEYWORD`; target address-space identifiers become `C_ID_ADDRSPACE`; typedefs become `C_ID_TYPENAME`; Objective-C class names become `C_ID_CLASSNAME` unless shadowed or raw identifiers are required.
- Objective-C lexical behavior is strongly context-sensitive. The lexer treats protocol qualifier keywords, property attributes, `@` keywords, and C++-like Objective-C keywords differently depending on parser flags such as `objc_pq_context`, `objc_property_attr_context`, `objc_could_be_foreach_context`, and `objc_need_raw_identifier`.
- Raw token lookahead is used where regular reclassification could change semantics, especially to decide whether Objective-C `[[...]]` is a C23 attribute sequence. Raw tokens are cached in `parser->raw_tokens` and later completed by normal lexing.
- Lookahead routines fill exactly enough tokens for the requested depth. `c_parser_consume_token` advances by pointer when parsing from an alternate token vector, otherwise shifts the small buffer; consuming resets `seen_string_literal`.

## Error Handling And Recovery

- `c_parser_error_richloc` suppresses cascading diagnostics through `parser->error`, detects version-control conflict markers, and adds a missing-header hint when a string-literal macro may have been intended after a string literal.
- `token_pair` plus `matching_parens` and `matching_braces` centralize open/close matching diagnostics and secondary locations.
- `c_parser_require`, `c_parser_require_keyword`, `c_parser_skip_until_found`, `c_parser_skip_to_end_of_parameter`, `c_parser_skip_to_closing_brace`, `c_parser_skip_to_pragma_eol`, `c_parser_skip_to_pragma_omp_end_declare_variant`, and `c_parser_skip_to_end_of_block_or_statement` define the chunk's recovery behavior. They track brace/paren/square nesting, preserve pragma termination rules, and restore synthetic OpenMP-attribute pragma token streams when their EOF sentinel is reached.
- `disable_extension_diagnostics` and `restore_extension_diagnostics` pack and restore pedantic and compatibility warning flags for `__extension__`.

## Top-Level Control Flow

- `c_parser_translation_unit` loops until EOF, collecting garbage each external declaration and freeing parser-obstack allocations back to a stable mark. After parsing, it reports incomplete static record declarations, checks unclosed OpenMP declare-target/assumes/declare-variant stacks, finalizes deferred OpenMP declare-variant mappings, and invokes the analyzer translation-unit finish hook.
- `c_parser_external_declaration` dispatches on top-level tokens: `__extension__`, `asm`, Objective-C `@interface`/`@implementation`/`@class`/`@protocol`/property/synthesize/dynamic/end, stray semicolons, pragmas, Objective-C method definitions, or generic declaration/function-definition parsing.
- `c_parser_declaration_or_fndef` is the central top-level and nested declaration parser. It parses specifiers, handles empty declarations and attributes, then loops over declarators to decide data declarations versus function definitions. It starts/finishes declarations, handles `__auto_type`, C23 `auto`, `constexpr`, initializers, old-style parameter declarations, nested functions, GIMPLE/RTL function bodies, OpenACC routine annotations, and OpenMP declare-simd/declare-variant attributes.

## Declarations, Types, And Declarators

- `c_parser_declspecs` accepts storage classes, type specifiers, qualifiers, `_Atomic`, `_BitInt`, `typeof`/`typeof_unqual`, `__auto_type`, decimal/fixed-point/intN extensions, `_Alignas`, GNU attributes, C23 attributes at allowed positions, Objective-C protocol-qualified types, and GIMPLE/RTL markers. It updates `c_declspecs` through helper APIs such as `declspecs_add_type`, `declspecs_add_qual`, `declspecs_add_scspec`, and `declspecs_add_attrs`.
- `c_parser_enum_specifier` supports C23 fixed underlying enum types, GNU and standard attributes, trailing commas, GNU range expressions in enumerator values, and forward enum references. It uses `start_enum`, `build_enumerator`, `finish_enum`, and `parser_xref_tag`.
- `c_parser_struct_or_union_specifier` supports standard/GNU attributes, Objective-C `@defs`, empty/extra-semicolon GNU extensions, pragmas inside structs, anonymous struct/union members, and `finish_struct`.
- `c_parser_struct_declaration` parses member declarations, static assertions, unnamed bit-fields, bit-field widths, postfix attributes, and unnamed struct/union fields via `grokfield`.
- `c_parser_typeof_specifier` handles expression and type-name forms, evaluation-warning inhibition, variably modified type side effects, bit-field rejection, `typeof_unqual` qualifier stripping, and standard `typeof` function-type qualifier normalization.
- `c_parser_declarator`, `c_parser_direct_declarator`, and `c_parser_direct_declarator_inner` recursively construct pointer, array, function, parenthesized, identifier, abstract, and parameter declarators. They preserve historical ambiguity choices around typedef redeclaration, GNU attributes inside parentheses, and empty parameter lists.
- Parameter parsing uses `c_parser_parms_declarator`, `c_parser_parms_list_declarator`, and `c_parser_parameter_declaration`, with scope setup, old-style identifier lists, forward parameter declarations, C23 unnamed `...`, pragma acceptance between parameters, location ranges, and array-size side-effect expressions.

## Attributes And OpenMP Attribute Bridging

- GNU attributes are parsed by `c_parser_gnu_attribute_any_word`, `c_parser_attribute_arguments`, `c_parser_gnu_attribute`, and `c_parser_gnu_attributes`. The implementation accepts selected keywords as attribute names, canonicalizes names, supports identifier-leading argument forms, special string-only arguments for some standard-syntax attributes, and disables string translation while parsing GNU attributes.
- Standard C23 attributes are parsed by `c_parser_std_attribute`, `c_parser_std_attribute_list`, `c_parser_std_attribute_specifier`, and `c_parser_std_attribute_specifier_sequence`. Namespaced tokens, GNU namespace attributes, `[[__extension__ ...]]`, argument balancing, and unknown standard attribute diagnostics are handled here.
- `c_parser_check_balanced_raw_token_sequence`, `c_parser_nth_token_starts_std_attributes`, and `c_parser_skip_std_attribute_spec_seq` supply raw-token balancing for attribute detection and skipping, especially important for Objective-C `[[`.
- `c_parser_omp_directive_args` and `c_parser_omp_sequence_args` store OpenMP attribute directive arguments as `C_TOKEN_VEC` nodes.
- `c_parser_handle_statement_omp_attributes` removes `omp::directive` attributes from statement attributes, validates directive categories and sequencing, rejects mixing with pragma syntax, and injects a temporary pragma token stream into `parser->tokens`.
- `c_parser_handle_directive_omp_attributes` extracts declaration-level `omp::decl` or `omp::directive(declare simd/variant)` clauses into token vectors for later OpenMP declaration handling.
- `c_parser_handle_musttail` removes GNU or Clang `musttail` attributes before a `return` and records the fact in `attr_state`.

## Initializers

- `c_parser_initializer` distinguishes braced and scalar initializers, rejects non-empty initialization of variable-sized objects, handles the `int x = x` warning suppression extension, and applies lvalue-to-rvalue conversion except for string constants and non-`constexpr` compound literals.
- `c_parser_braced_init` manages incremental initialization state, nested initializer levels, empty C23 initializer braces and padding-zeroing metadata, `CPP_EMBED` raw data tokens, `last_init_list_comma`, restoration of `c_omp_array_section_p`, and source ranges.
- `c_parser_initelt` parses designators: GNU `field:`, `.field`, `[index]`, `[first ... second]`, and Objective-C ambiguity where `[receiver message]` can be an expression initializer rather than an array designator.
- `c_parser_initval` parses nested braced or scalar initializer values, processes the element, and contains an optimization that converts long comma-separated integer byte initializers into `RAW_DATA_CST` backed by a `STRING_CST` owner to reduce compile-time and memory.

## Compound Statements And Labels

- `c_parser_compound_statement` requires `{`, starts a compound statement scope with `c_begin_compound_stmt`, delegates body parsing to `c_parser_compound_statement_nostart`, and finishes with `c_end_compound_stmt`.
- `c_parser_compound_statement_nostart` parses label declarations, mixed declarations/statements, standard attributes that may prefix labels/statements/declarations, `__extension__` disambiguation, pragmas, EOF and stray `else` recovery, and OpenMP canonical loop-nest intervening-code tracking.
- OpenMP loop-body support in this chunk includes `check_omp_intervening_code` diagnostics and `add_structured_block_stmt` wrapping of intervening statement lists in `OMP_STRUCTURED_BLOCK`.
- `c_parser_all_labels` consumes consecutive case/default/user labels and statement attributes when the caller requires a statement next.
- `c_parser_label` handles `case`, GNU case ranges, `default`, and user labels with GNU and standard attributes. When inside an OpenMP metadirective reparse, user labels may be mangled with `mangle_metadirective_region_label`. Labels record fallthrough metadata from token flags.

## Dependencies

- The chunk depends heavily on GCC front-end tree APIs (`tree`, `c_expr`, `c_declspecs`, `c_declarator`, `c_arg_info`, `c_parm`), diagnostic APIs (`error_at`, `pedwarn`, `gcc_rich_location`, fix-it hints), lexer APIs (`c_lex_with_flags`, `cpp_*`, `parse_in`), parser obstacks, GGC vectors, and current statement-list/function state.
- Semantic construction is delegated to many C front-end helpers: `finish_declspecs`, `start_decl`, `finish_decl`, `start_function`, `finish_function`, `start_init`, `finish_init`, `process_init_element`, `start_enum`, `finish_enum`, `start_struct`, `finish_struct`, `grokfield`, `groktypename`, `build_c_parm`, `get_parm_info`, and tag lookup helpers.
- Objective-C hooks include class-name lookup, protocol-qualified types, `@defs`, message expression building, method/class/protocol/property parsing, and implementation finishing.
- OpenMP/OpenACC hooks include directive categorization, declare-simd/declare-variant finishing, routine finishing, loop-nest parsing, and directive pragmas.
- Analyzer support depends on `analyzer/analyzer-language.h` and on temporarily creating a libcpp reader to parse numeric macro tokens.

## Risks And Invariants

- Token reclassification is scope-sensitive. Any new parser path that changes scopes after lookahead may need `c_parser_maybe_reclassify_token`; stale `C_ID_TYPENAME` versus `C_ID_ID` classification can change declaration/expression disambiguation.
- Raw-token lookahead and normal lookahead share state. Attribute detection, Objective-C `[[...]]`, and OpenMP attribute pragma injection must leave `raw_tokens_used`, `tokens`, and `tokens_avail` consistent or later token consumption will misparse.
- Error recovery must avoid consuming `CPP_PRAGMA_EOL` while `in_pragma` and must restore `in_omp_attribute_pragma` token streams at synthetic EOF. Several skip helpers duplicate this restoration logic.
- `__extension__` mutates global diagnostic flags, including libcpp options. All paths must restore flags, especially recursive declaration parsing paths.
- `c_parser_declaration_or_fndef` is high risk: it interleaves syntax disambiguation with semantic side effects, declaration insertion, sanitizer suppression for invalid parameter initializers, OpenMP/OpenACC annotations, old-style parameter scopes, nested function contexts, and GIMPLE/RTL body parsing.
- Initializer parsing uses obstacks, global initializer state, static `vals_to_ignore`, and token peeking/consumption for `RAW_DATA_CST` optimization. Off-by-one token consumption or failure to restore `c_omp_array_section_p` would affect later initializer elements.
- C23 features (`auto`, `constexpr`, attributes, enum underlying types, empty initializer braces, `typeof`) are mixed with GNU extensions and older dialect diagnostics; changing feature gates can alter both accepted syntax and pedwarn behavior.
- OpenMP attribute-to-pragma conversion intentionally rewrites parser input. It must reject incompatible combinations such as multiple construct directives or mixing attribute and pragma syntax on the same statement/declaration.

## Unresolved Cross-Chunk References

- Expression parsing bodies used throughout this chunk are later in the file: `c_parser_expr_no_commas`, conditional/binary/cast/unary/postfix expression parsers, `c_parser_expression`, `c_parser_expr_list`, string literals, generic selections, and builtin argument parsing.
- Statement parsing after the label comment begins just beyond this range: `c_parser_statement`, selection/iteration/jump/asm statement parsing, named loop handling, conditions, and Objective-C statement forms.
- Pragma and OpenMP/OpenACC directive parsers are forward-declared here but implemented later, including `c_parser_pragma`, `c_parser_omp_construct`, all OpenMP clause parsers, OpenACC constructs, declare-target/declare-variant/requires/assume handling, and transaction parsing.
- Objective-C class/protocol/method/property/message parser bodies are outside this chunk, though called from top-level, declaration, initializer, and label-related paths.
- File entry and RTL/GIMPLE details are outside this range: `c_parse_file`, `c_parser_parse_rtl_body`, and much of `c_parser_parse_gimple_body` integration.
- The final behavior of `parser->omp_for_parse_state`, `parser->omp_metadirective_state`, and `parser->in_omp_decl_attribute` depends on later OpenMP parser sections that set and clear those fields.


### chunk_300996c8f224_0002 lines 8271-16733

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


### chunk_8c6c3832b704_0003 lines 16734-25821

# Chunk Research: chunk_8c6c3832b704_0003

Source path: `sources/gcc/gcc/c/c-parser.cc`
Line range: 16734-25821

## Scope

This chunk is the central C front-end parser implementation for many OpenACC and OpenMP clauses and the first large group of executable directives. It starts in the OpenACC/OpenMP variable-list helper area, parses most clause syntaxes, dispatches clause names through `c_parser_oacc_all_clauses` and `c_parser_omp_all_clauses`, builds OpenACC constructs such as `cache`, `data`, `declare`, `enter/exit data`, `host_data`, `loop`, `kernels`, `parallel`, `serial`, `routine`, `update`, and `wait`, and implements standalone OpenMP directives such as `allocate`, `atomic`, `barrier`, `critical`, `depobj`, and `flush`. The end of the chunk covers OpenMP scan/doacross loop-body support and canonical loop parsing for `loop`, `simd`, and `for`, then stops inside the beginning of `c_parser_omp_master`.

The code is parser-facing rather than a stable external API. Its outputs are GCC `tree` nodes, clause chains, declaration attributes, parser-state mutations, diagnostics, and calls into semantic finishers such as `c_finish_omp_clauses`, `c_finish_omp_for`, `c_finish_omp_atomic`, and OpenACC/OpenMP construct finishers.

## APIs And Entry Points

- `struct omp_dim` records parsed array-section dimensions with `low_bound`, `length`, source `loc`, and whether the original syntax had no colon.
- `c_parser_omp_variable_list` is the shared variable-list parser. It handles identifiers, predefined function identifiers, component references, array references/sections, depend/affinity expression fallback, and map-lvalue normalization into `OMP_ARRAY_SECTION` nodes.
- `c_parser_omp_var_list_parens` wraps variable-list parsing with required parentheses and special-cases `parser->in_omp_decl_attribute`.
- OpenACC clause helpers include `c_parser_oacc_data_clause`, `c_parser_oacc_data_clause_deviceptr`, `c_parser_oacc_single_int_clause`, `c_parser_oacc_shape_clause`, `c_parser_oacc_simple_clause`, `c_parser_oacc_clause_async`, `c_parser_oacc_clause_tile`, `c_parser_oacc_clause_wait`, and `c_parser_oacc_compute_clause_self`.
- OpenMP clause helpers in this range cover default, first/private/shared/lastprivate/copyin/copyprivate, if/final/indirect, numeric clauses, defaultmap, use/is/has device pointer/address, order/bind/ordered/schedule/proc_bind/dist_schedule/device/device_type, reduction/linear/aligned/allocate/uses_allocators, affinity/depend/doacross/iterators, map/from/to, interop/init/use/destroy/detach/dyn_groupprivate, safelen/simdlen/nontemporal, full/partial, novariants/nocontext, branch/cancel-kind/order-kind, nogroup/untied, num_teams/thread_limit, priority/hint/filter.
- `c_parser_oacc_all_clauses` and `c_parser_omp_all_clauses` are the primary clause dispatchers. They convert pragma clause tokens into clause trees, validate each clause against a directive-specific mask, optionally finish clauses, and consume pragma end-of-line tokens.
- OpenACC construct parsers in this chunk are `c_parser_oacc_cache`, `c_parser_oacc_data`, `c_parser_oacc_declare`, `c_parser_oacc_enter_exit_data`, `c_parser_oacc_host_data`, `c_parser_oacc_loop`, `c_parser_oacc_compute`, `c_parser_oacc_routine`, `c_finish_oacc_routine`, `c_parser_oacc_update`, and `c_parser_oacc_wait`.
- OpenMP standalone/structured parsers include `c_parser_omp_allocate`, `c_parser_omp_atomic`, `c_parser_omp_barrier`, `c_parser_omp_critical`, `c_parser_omp_depobj`, and `c_parser_omp_flush`.
- Loop and scan APIs include `c_parser_omp_section_scan`, `c_parser_omp_structured_block_sequence`, `c_parser_omp_scan_loop_body`, `c_parser_omp_next_tokens_can_be_canon_loop`, `c_parser_omp_loop_nest`, `c_parser_omp_for_loop`, `omp_split_clauses`, `c_parser_omp_loop`, `c_parser_omp_simd`, and `c_parser_omp_for`.
- Directive-specific clause masks are defined for OpenACC data/declare/enter-exit/host_data/loop/compute/routine/update/wait and OpenMP critical/loop/simd/for.

## Control Flow

Clause parsing is mostly a two-stage flow. Directive parsers first build an allowed-clause bitmask and call either `c_parser_oacc_all_clauses` or `c_parser_omp_all_clauses`. Those dispatchers repeatedly parse clause names, call a clause-specific helper, remove clauses that are not permitted by the current mask, and finish the final chain unless the caller asked to split or delay finishing.

`c_parser_omp_variable_list` is the foundational list parser. Normal clause lists resolve names with `lookup_name`, report undeclared variables, then optionally parse member selections and array-section brackets. For `depend` and `affinity`, it temporarily copies tokens for one locator/expression into an `auto_vec`, swaps `parser->tokens` and `parser->tokens_avail`, attempts identifier/section parsing, and falls back to expression parsing when the locator is not a simple list item. For map-style lvalue parsing, it enables `c_omp_array_section_p`, parses an expression, marks it read, and rewrites `ARRAY_REF`, `INDIRECT_REF`, and nested `OMP_ARRAY_SECTION` forms into a normalized section nest before building an `OMP_CLAUSE_MAP`, `TO`, or `FROM` clause.

OpenACC data-like clauses map user spelling to `GOMP_MAP_*` kinds after variable-list parsing. `copyin(readonly: ...)` and `cache(readonly: ...)` add readonly flags. `deviceptr` deliberately uses an `OMP_CLAUSE_ERROR` variable-list pass, then validates each item as a variable with pointer type before producing `GOMP_MAP_FORCE_DEVICEPTR` clauses.

Most scalar clauses follow a repeated pattern: require parentheses, parse an expression, apply lvalue-to-rvalue conversion, fold with `c_fully_fold`, validate type or constness, check duplicates, build an `OMP_CLAUSE_*`, fill the clause-specific operand, and chain it onto the list. Positive/non-negative numeric clauses often attempt constant diagnostics by folding a comparison against zero and warning before substituting a conservative value.

OpenMP modifier-heavy clauses use raw-token lookahead to disambiguate syntax before consuming tokens. `if` detects directive-name modifiers including multi-token target forms. `map`, `to`, `from`, `affinity`, `depend`, `uses_allocators`, `linear`, `init`, `dyn_groupprivate`, and `prefer_type` all inspect balanced token sequences to distinguish modifiers from list items, then attach iterator scopes, mapper sentinels, memory-space/traits data, or modifier flags to newly built clauses.

OpenACC construct parsers consume clauses and then either build a standalone statement or parse a following structured block/loop. `data`, `host_data`, and compute constructs start an OpenMP-style parallel block with `c_begin_omp_parallel`, parse a structured block, and call the relevant OpenACC finisher. `loop` calls the shared OpenMP canonical-loop parser. `kernels`, `parallel`, and `serial` have a special path for an immediately following `loop` token, splitting loop clauses from enclosing compute clauses.

`c_parser_oacc_declare` validates each parsed map clause against declaration context. It rejects array sections, checks scope and global/local constraints, detects duplicate OpenACC declare-target attributes, attaches either `omp declare target` or `omp declare target link`, and updates offload bookkeeping for global bindings. Local declarations also emit an `OACC_DECLARE` statement.

`c_parser_oacc_routine` supports both named `routine(name)` pragmas and unnamed pragmas that must immediately precede one function declaration or definition. It parses routine clauses, reverses them for diagnostics, validates the referred declaration is a function, and delegates to `c_finish_oacc_routine`, which verifies compatibility, rejects use-after-definition/use, writes routine dimension attributes, and adds `omp declare target`.

`c_parser_omp_allocate` parses a parenthesized allocate list followed by optional `allocator(...)` and `align(...)` clauses. It validates scope, forbids function parameters, rejects duplicate allocate attributes, enforces static-variable allocator restrictions, walks allocator expressions to ensure referenced variables were declared earlier and not modified between the declaration and allocate directive, and stores an `omp allocate` attribute on each variable.

`c_parser_omp_atomic` is a large grammar recognizer for OpenACC/OpenMP atomic forms. It first parses atomic clauses such as read/write/update/capture/compare/weak/fail, memory order, and hint. It then normalizes default memory order from `omp_requires_mask`, validates incompatible orders for read/write, parses the statement or structured block, recognizes update operators, assignment-update forms, capture old/new forms, and OpenMP compare forms with conditional expressions or `if` statements. Successful parses call `c_finish_omp_atomic` with the selected atomic code, operator, operands, memory order, capture target, compare result target, swapped flag, and weak flag.

`c_parser_omp_depobj` parses the depobj lvalue expression, then one of `depend`, `destroy`, or `update` clauses. `depend` reuses the normal depend-clause parser and finishes its clauses immediately. `destroy(depobj)` checks lvalueness and warns if the destroy argument differs from the main depobj expression. `update` records a dependence kind for the semantic finisher.

Scan and loop parsing are recursive. `c_parser_omp_for_loop` derives the required loop count from `collapse`, OpenACC `tile`, OpenMP `sizes`, or `ordered(n)`, initializes an `omp_for_parse_data` record, and calls `c_parser_omp_loop_nest`. Each loop-nest level parses a canonical `for`, records decl/init/cond/incr into vectors, and then either recurses into the next loop, parses braced intervening code, or parses the final loop body. Declared iteration variables are pulled out of nested `BIND_EXPR`s and re-pushed around the final `OMP_FOR`. After semantic finishing, it checks iterator-variable misuse and intervening-code bindings, folds loop bounds/increments, moves invalid `lastprivate` clauses out of composite parallel clauses, and installs final loop clauses.

`c_parser_omp_loop_nest` also recognizes OpenMP loop transformation constructs (`tile`, `unroll`) and C23 standard attributes that represent OpenMP directives. It validates that transformations generate enough canonical loops for the current collapse/ordered depth. `c_parser_omp_scan_loop_body` parses the special two-part loop body around `#pragma omp scan`, builds two `OMP_SCAN` nodes, and attaches inclusive/exclusive scan clauses to the second part.

`c_parser_omp_for`, `c_parser_omp_simd`, and `c_parser_omp_loop` are wrappers around the shared loop parser. They append directive names to the mutable `p_name` buffer, extend allowed clause masks, optionally split composite construct clauses with `omp_split_clauses`, open a compound statement wrapper, parse the canonical loop, close the block, and add the wrapper statement. `c_parser_omp_for` additionally recognizes `for simd`, handles `flag_openmp_simd` without full OpenMP, and adjusts `nowait`, `ordered`, and `linear` permissions for composite contexts.

## State And Data Dependencies

- `parser->tokens` and `parser->tokens_avail` are temporarily replaced while parsing `depend` and `affinity` locators. Correct restoration is essential because the outer parser continues with the original pragma token stream.
- `parser->in_omp_decl_attribute` changes variable-list behavior so declaration attributes can synthesize a single clause directly from the current declaration.
- `parser->omp_attrs_forbidden_p` is set while parsing a structured block under OpenMP/OpenACC to avoid nested OpenMP attribute misuse.
- `parser->omp_for_parse_state` is the shared recursive loop-nest state. This chunk reads and writes `declv`, `initv`, `condv`, `incrv`, `pre_body`, `bindings`, `for_loc`, `count`, `depth`, `want_nested_loop`, `in_intervening_code`, `fail`, `inscan`, `saw_intervening_code`, and `code`; the structure definition is earlier in the file.
- Global/parser-side flags include `c_omp_array_section_p`, `c_in_omp_for`, `in_statement`, `flag_openmp`, `flag_openmp_simd`, `flag_isoc99`, `omp_requires_mask`, `current_function_decl`, `cur_stmt_list`, and `parser->error`.
- Clause chains are singly linked through `OMP_CLAUSE_CHAIN`. Many helpers return the new chain head and treat `list` as a boundary for modifying only newly parsed clauses.
- Iterator modifiers push a temporary scope and attach the resulting block into `TREE_VEC_ELT(iterators, 5)` after `pop_scope`; consumers store the iterator vector either in `OMP_CLAUSE_ITERATORS` or inside a `TREE_LIST` wrapping `OMP_CLAUSE_DECL`.
- OpenACC declare/routine code mutates declaration attributes (`DECL_ATTRIBUTES`), declaration usage state, offload flags (`symtab_node::offloadable`, `g->have_offload`, `offload_vars`), and routine dimension attributes.
- Atomic parsing uses many temporary operands (`lhs`, `rhs`, `v`, `r`, `lhs1`, `rhs1`, unfolded forms) and uses `c_tree_equal` heavily to prove grammar equivalence between parsed lvalues and the memory expression required by the OpenMP atomic grammar.
- Loop parsing owns implicit compound scopes for each `for` depth and moves iteration declarations out of those scopes into `data.bindings` so the final `OMP_FOR` has the binding shape expected by later lowering.

## Dependencies

- Token and parser utilities from earlier code: `c_parser_peek_token`, `c_parser_peek_2nd_token`, raw nth-token lookahead, balanced raw-token checks, `matching_parens`, `c_parser_require`, `c_parser_consume_token`, `c_parser_consume_pragma`, pragma EOL skipping, expression parsers, declaration parsers, statement parsers, and standard attribute parsers.
- Name/type and expression helpers: `lookup_name`, `undeclared_variable`, `groktypename`, `pushdecl`, `push_scope`, `pop_scope`, `convert_lvalue_to_rvalue`, `default_function_array_read_conversion`, `default_function_array_conversion`, `c_objc_common_truthvalue_conversion`, `c_fully_fold`, `mark_exp_read`, `lvalue_p`, `non_lvalue`, `build_modify_expr`, `build_component_ref`, `build_indirect_ref`, `build_array_ref`, and `build_omp_array_section`.
- OpenMP/OpenACC semantic finishers and validators: `c_finish_omp_clauses`, `c_finish_omp_for`, `c_finish_omp_atomic`, `c_finish_omp_barrier`, `c_finish_omp_critical`, `c_finish_omp_depobj`, `c_finish_omp_flush`, `c_finish_oacc_data`, `c_finish_oacc_host_data`, `c_finish_oacc_wait`, `c_finish_omp_construct`, `c_oacc_split_loop_clauses`, `c_omp_split_clauses`, `c_omp_reduction_lookup`, `c_omp_reduction_id`, `c_omp_check_loop_iv`, `c_omp_check_loop_binding_exprs`, and OpenACC routine validators/builders.
- GCC tree infrastructure: `tree`, `TREE_CODE`, `TREE_OPERAND`, `TREE_TYPE`, `build_omp_clause`, `build_tree_list`, `tree_cons`, `make_tree_vec`, `make_node`, `build_int_cst`, `fold_build2_loc`, `protected_set_expr_location`, `OMP_CLAUSE_*` accessors, `OMP_FOR_*` accessors, `BIND_EXPR_*`, `BLOCK_VARS`, and declaration/type predicates.
- Diagnostics depend on `error_at`, `warning_at`, `inform`, `c_parser_error`, `gcc_rich_location`, fix-it insertion/replacement/removal, and OpenMP deprecation warning options.
- Directive and clause identity depends on enums and tables defined elsewhere: `pragma_omp_clause`, `pragma_kind`, `omp_clause_code`, `tree_code`, `gomp_map_kind`, `omp_clause_defaultmap_kind`, `omp_clause_depend_kind`, `omp_clause_doacross_kind`, `omp_memory_order`, clause masks, and `omp_clause_code_name`.

## Risks And Edge Cases

- `c_parser_omp_variable_list` swaps parser token buffers for `depend` and `affinity`. Most successful paths restore them before the next list item, but early parse errors inside this temporary-token mode are subtle and must preserve token ownership and `tokens_avail` invariants.
- The map-lvalue normalization rewrites already parsed expression trees into `OMP_ARRAY_SECTION` nests. It handles several forms (`OMP_ARRAY_SECTION`, `ARRAY_REF`, `INDIRECT_REF`, `COMPOUND_EXPR`, conversions) but relies on tree shapes produced by earlier expression parsing; new expression tree forms could be silently under-normalized.
- Several helpers validate duplicate clauses before or after parsing but intentionally allow or only warn for duplicates in some cases (`bind`, `dist_schedule`). Later semantic finishers must tolerate those policy differences.
- Many clause parsers recover by skipping to a closing parenthesis. When nested modifiers have their own parenthesis groups, a malformed modifier can cause coarse recovery and hide following clause tokens.
- Iterator modifier parsing pushes a scope before fully validating all syntax. Most error paths pop the scope when `iterators` is non-null, but maintenance changes could easily leak or double-pop scopes.
- Raw-token lookahead is used to distinguish modifiers from identifiers in `map`, `to`, `from`, `uses_allocators`, `linear`, and related clauses. These paths are sensitive to token indexing, balanced-sequence counting, and keywords that are still raw `CPP_NAME` tokens.
- `c_parser_oacc_declare` uses one `error` flag for all clauses and only applies attributes inside the per-clause loop when `!error`. Once an earlier clause sets the flag, later otherwise-valid clauses are not attributed.
- `c_parser_oacc_wait` uses `strcpy (p_name, " wait")` instead of appending to the existing pragma name buffer; this may be intentional because the caller has already initialized a name, but it is a visible inconsistency with nearby `strcat` usage.
- `c_parser_omp_allocate` reports several per-variable errors using `OMP_CLAUSE_LOCATION (nl)` rather than the current clause `c`; if list items have different source locations, diagnostics may point at the head item.
- Atomic parsing is highly grammar-sensitive. It depends on `c_tree_equal` to prove that syntactically separate expressions refer to the same memory location; expressions with side effects, conversions, or equivalent but differently shaped trees may reject even if semantically equivalent.
- `c_parser_omp_atomic` performs complex error recovery for structured blocks and optional extra scopes. Missing braces or semicolons can drive multiple skip paths, so parser synchronization is a key regression risk.
- Canonical loop parsing temporarily sets `in_statement` to forbid control flow in loop headers, then changes it again for final bodies. Any new early return in `c_parser_omp_loop_nest` must restore this state.
- `c_parser_omp_for_loop` stores `parser->omp_for_parse_state = &data`, where `data` is stack allocated. It restores the previous pointer at normal exit, but error paths inside recursive parsing must not leave the pointer escaped after return.
- Loop transformation handling in `c_parser_omp_loop_nest` fills remaining decl/init/cond/incr vector entries with `NULL_TREE` after a transformation. Later finishers must interpret those nulls consistently.
- The chunk ends inside `c_parser_omp_master`, so the control flow for `master taskloop` and subsequent OpenMP construct parsers is incomplete here.

## Unresolved Cross-Chunk References

- The chunk begins after a comment already in progress; surrounding comment context and earlier OpenMP parser state definitions, including `struct omp_for_parse_data`, are outside this line range.
- Parser primitives, token structure definitions, pragma dispatch entry points, and the earlier `c_parser_pragma` switch that calls many of these functions are outside this chunk.
- Clause-name recognition via `c_parser_omp_clause_name` and the enum values for `PRAGMA_OMP_CLAUSE_*` and `PRAGMA_OACC_CLAUSE_*` are defined elsewhere.
- Many semantic finishers and validators are external to this range, so final legality of clauses, lowering behavior, and runtime mapping semantics must be connected with `c-typeck.cc`, OpenMP/OpenACC semantic code, and later lowering passes.
- `c_parser_oacc_wait_list` is used here but not defined in this chunk.
- `c_parser_omp_tile` and `c_parser_omp_unroll` are forward-declared here and called by loop transformation parsing, but their definitions are later in the file beyond this range.
- Later directive parsers for `taskloop`, `masked`, `parallel`, `sections`, `single`, `task`, `teams`, `distribute`, target constructs, declare/requires/assume/metadirective, and the main `c_parser_omp_construct` continuation are outside this chunk.
- The chunk stops midway through `c_parser_omp_master`; its remaining behavior and any interaction with `taskloop` are in the next chunk.


### chunk_ba11ecfb56fe_0004 lines 25822-31417

# Chunk Research: chunk_ba11ecfb56fe_0004

Source path: `sources/gcc/gcc/c/c-parser.cc`
Line range: 25822-31417

## Scope Overview

This chunk is the tail of GCC's C parser implementation. It starts in the middle of OpenMP `master` parsing, then covers many OpenMP construct, declarative, metadirective, assumption, target/offload, and taskloop parsers. It ends with GCC transactional-memory statement/expression parsing, the top-level C parser entry points, RTL body parsing, and inclusion of generated GC metadata.

The chunk is heavily coupled to earlier parser helpers in the same file: OpenMP clause parsers, structured-block and loop parsers, pragma dispatch, expression parsing, declaration parsing, and C front-end semantic finishers. It primarily builds and mutates GCC `tree` nodes and parser state rather than introducing independent data structures.

## APIs and Entry Points

### OpenMP Construct Parsers

- `c_parser_omp_masked(location_t, c_parser *, char *, omp_clause_mask, tree *, bool *)`
  - Parses `#pragma omp masked` and combined `masked taskloop`.
  - Updates the textual pragma name buffer with `" masked"` and extends the clause mask with `OMP_MASKED_CLAUSE_MASK`.
  - When combined with `taskloop`, delegates to `c_parser_omp_taskloop`, wraps it in a compound statement under full OpenMP, then builds an `OMP_MASKED` with `c_finish_omp_masked`.
  - Splits combined clauses with `omp_split_clauses` when `cclauses` is provided and marks `OMP_MASKED_COMBINED`.

- `c_parser_omp_interop(c_parser *)`
  - Parses standalone `#pragma omp interop`.
  - Builds an `OMP_INTEROP` node, attaches parsed clauses, and adds it to the current statement list.

- `c_parser_omp_ordered(c_parser *, pragma_context, bool *)`
  - Parses structured `ordered`, `ordered depend`, and `ordered doacross`.
  - Returns whether a structured block was consumed or the caller should continue parsing.
  - Enforces compound-statement context for `depend`/`doacross` forms.

- `c_parser_omp_sections_scope(location_t, c_parser *)`
  - Parses the braced body of `sections`, scanning for `section` pragmas and creating `OMP_SECTION` entries inside an `OMP_SECTIONS` node.
  - Handles an initial implicit section if the body does not begin with `#pragma omp section`.

- `c_parser_omp_sections(location_t, c_parser *, char *, omp_clause_mask, tree *)`
  - Parses clauses for `sections`, handles combined-clause splitting, parses the section scope, and attaches `OMP_SECTIONS_CLAUSES`.

- `c_parser_omp_parallel(location_t, c_parser *, char *, omp_clause_mask, tree *, bool *)`
  - Parses `parallel` and combined forms:
    - `parallel for`
    - `parallel masked`
    - `parallel master`
    - `parallel loop`
    - `parallel sections`
  - Starts an OpenMP parallel block with `c_begin_omp_parallel`, delegates to the nested construct parser, finishes with `c_finish_omp_parallel`, and sets `OMP_PARALLEL_COMBINED` where appropriate.
  - Special-cases `parallel masked` and `parallel master` so the combined flag is set only if the nested masked/master itself consumed a combined `taskloop`.

- `c_parser_omp_single(location_t, c_parser *, bool *)`
  - Builds `OMP_SINGLE`, parses clauses, parses a structured block, and adds the statement.

- `c_parser_omp_scope(location_t, c_parser *, bool *)`
  - Builds `OMP_SCOPE`, parses clauses, parses a structured block, and adds the statement.

- `c_parser_omp_dispatch_body(c_parser *)`
  - Parses the required dispatch body expression: either a target function call or an assignment whose RHS is a target function call.
  - Builds a `MODIFY_EXPR` for assignment form and returns either a `CALL_EXPR`, `MODIFY_EXPR`, or `error_mark_node`.

- `c_parser_omp_dispatch(location_t, c_parser *)`
  - Parses `#pragma omp dispatch`, extracts `depend` clauses into a synthetic empty `OMP_TASK`, parses the dispatch body, wraps the actual target call in `IFN_GOMP_DISPATCH`, and stores the original expression in `OMP_DISPATCH_BODY`.

- `c_parser_omp_task(location_t, c_parser *, bool *)`
  - Parses task clauses, starts a task block, parses one statement, and returns `c_finish_omp_task`.

- `c_parser_omp_taskwait(c_parser *)`
  - Parses `taskwait`.
  - If clauses are present, represents it as an empty `OMP_TASK` carrying those clauses; otherwise calls `c_finish_omp_taskwait`.

- `c_parser_omp_taskyield(c_parser *)`
  - Parses pragma EOL and emits `c_finish_omp_taskyield`.

- `c_parser_omp_taskgroup(location_t, c_parser *, bool *)`
  - Parses `taskgroup` clauses and structured body, then calls `c_finish_omp_taskgroup`.

- `c_parser_omp_cancel(c_parser *)`
  - Parses cancel clauses and calls `c_finish_omp_cancel`.

- `c_parser_omp_cancellation_point(c_parser *, pragma_context)`
  - Requires the second word `point`, enforces compound-statement context, parses clauses, and calls `c_finish_omp_cancellation_point`.

- `c_parser_omp_distribute(location_t, c_parser *, char *, omp_clause_mask, tree *, bool *)`
  - Parses `distribute`, plus combined `distribute simd` and `distribute parallel ...`.
  - For combined forms, parses the nested construct in a temporary compound statement and creates an outer `OMP_DISTRIBUTE` node.
  - For standalone form, delegates to `c_parser_omp_for_loop` with `OMP_DISTRIBUTE`.

- `c_parser_omp_teams(location_t, c_parser *, char *, omp_clause_mask, tree *, bool *)`
  - Parses `teams`, plus combined `teams distribute` and `teams loop`.
  - Builds `OMP_TEAMS`, attaches split teams clauses, records body, and marks `OMP_TEAMS_COMBINED` for combined forms.

- `c_parser_omp_target_data(location_t, c_parser *, bool *)`
  - Parses `target data` clauses, instantiates mappers, finishes clauses, adjusts map clauses, validates map kinds, requires at least one effective mapping or device pointer/address clause, and builds `OMP_TARGET_DATA`.

- `c_parser_omp_target_update(location_t, c_parser *, pragma_context)`
  - Parses `target update`, rejects statement-only context, requires at least one `to` or `from` clause, records target use in `omp_requires_mask`, and emits `OMP_TARGET_UPDATE`.

- `c_parser_omp_target_enter_data(location_t, c_parser *, pragma_context)`
  - Requires the keyword `data`, rejects statement-only context, records target use, parses and validates map clauses, rewrites `tofrom` variants to `to`, and emits `OMP_TARGET_ENTER_DATA`.

- `c_parser_omp_target_exit_data(location_t, c_parser *, pragma_context)`
  - Requires `data`, rejects statement-only context, records target use, parses and validates map clauses under `C_ORT_OMP_EXIT_DATA`, rewrites `tofrom` variants to `from`, and emits `OMP_TARGET_EXIT_DATA`.

- `c_parser_omp_target(c_parser *, pragma_context, bool *)`
  - Main target parser. Handles:
    - Combined `target teams`
    - Combined `target parallel`
    - Combined `target simd`
    - `target data`
    - `target enter data`
    - `target exit data`
    - `target update`
    - Standalone structured `target`
  - For combined `target teams`, evaluates `num_teams` and `thread_limit` expressions on the host by creating `TARGET_EXPR` temporaries and adding firstprivate clauses to the target split.
  - Validates allowed map kinds and sets `cfun->has_omp_target = true`.

- `c_parser_omp_taskloop(location_t, c_parser *, char *, omp_clause_mask, tree *, bool *)`
  - Parses `taskloop` and combined `taskloop simd`.
  - Removes `in_reduction` from allowed clauses when combined under `parallel master`.
  - Delegates loops to `c_parser_omp_for_loop`, with post-processing by `c_finish_taskloop_clauses`.

- `c_parser_omp_tile_sizes(c_parser *, location_t)`
  - Parses `sizes(...)` for `tile`, requires positive integral constants, normalizes bad values to `1`, and returns an `OMP_CLAUSE_SIZES` clause.

- `c_parser_omp_tile(location_t, c_parser *, bool *)`
  - Parses `tile sizes(...)`, then parses an `OMP_TILE` loop.

- `c_parser_omp_unroll(location_t, c_parser *, bool *)`
  - Parses `unroll` clauses and an `OMP_UNROLL` loop.

- `c_parser_omp_nothing(c_parser *)`
  - Consumes `#pragma omp nothing` and its EOL.

- `c_parser_omp_error(c_parser *, pragma_context)`
  - Parses OpenMP `error` clauses: `at`, `severity`, and `message`.
  - For `at(execution)`, emits a runtime `GOMP_error` or `GOMP_warning` call and enforces compound-statement and non-intervening-code restrictions.
  - For compile-time form, emits a front-end diagnostic immediately.

- `c_parser_omp_assumption_clauses(c_parser *, bool)`
  - Parses assumption clauses used by `assume`, `assumes`, and `begin assumes`.
  - Handles `holds`, `absent`, `contains`, `no_openmp`, `no_openmp_constructs`, `no_openmp_routines`, `no_parallelism`, and implementation-extension `ext_*` clauses.
  - For `assume`, `holds(expr)` emits an internal `IFN_ASSUME` call.

- `c_parser_omp_assume(c_parser *, bool *)`
  - Parses assumption clauses and a structured block.

- `c_parser_omp_assumes(c_parser *)`
  - Consumes pragma and parses assumption clauses without a structured block.

- `analyze_metadirective_body(c_parser *, vec<c_token> &, vec<tree> &)`
  - Captures body tokens and visible labels for metadirective variants, tracking brace and parenthesis nesting.

- `c_parser_omp_metadirective(c_parser *, bool *)`
  - Parses `metadirective` variants, context selectors, directive alternatives, and optional body tokens.
  - Replays candidate directives through the normal pragma parser using temporary token buffers.
  - Builds `OMP_METADIRECTIVE` variants, attempts early resolution with `omp_early_resolve_metadirective`, and either expands or emits the metadirective node.

- `c_parser_omp_construct(c_parser *, bool *)`
  - Main parser dispatch for most OpenMP and OpenACC executable constructs in this chunk.
  - Consumes the pragma, switches on `pragma_kind`, delegates to the specific parser, and asserts non-unknown expression locations for emitted statements.

- `c_parser_omp_groupprivate(c_parser *)`
  - Parses variables and `device_type` clauses for OpenMP 6.0 `groupprivate`, but currently only emits `sorry_at`.

- `c_parser_omp_threadprivate(c_parser *)`
  - Parses `threadprivate` variable lists and marks valid global complete variables as thread-local with `C_DECL_THREADPRIVATE_P`.

### OpenMP Declarative Parsers

- `c_parser_omp_declare_simd(c_parser *, pragma_context)`
  - Collects one or more adjacent `declare simd` or `declare variant` pragmas as token vectors.
  - Requires an immediately following function declaration or definition, with special handling for external and compound contexts.

- `c_parser_omp_context_selector(c_parser *, omp_tss_code, tree)`
  - Parses one selector within a context selector set.
  - Supports scores, identifier/name-list/expression/clause-list properties, unknown selector warnings, and conversion of `simd` declare clauses to numeric properties.

- `c_parser_omp_context_selector_specification(c_parser *, tree)`
  - Parses `set={selector,...}` groups and returns a trait set list.

- `c_finish_omp_declare_variant(c_parser *, tree, tree)`
  - Finalizes `declare variant` after the base function is known.
  - Resolves the variant function, parses `match`, `adjust_args`, and `append_args`, merges enclosing begin-declare-variant contexts, checks type compatibility, and writes `omp declare variant base` / `omp declare variant variant args` attributes.

- `c_finish_omp_declare_simd(c_parser *, tree, tree, vec<c_token> *)`
  - Replays collected declaration pragma tokens after the target function declaration is parsed.
  - Adds `omp declare simd` attributes or calls `c_finish_omp_declare_variant`.

- `omp_start_variant_function(c_declarator *, tree)`
  - Helper for `begin declare variant`. Finds the identifier declarator, mangles it with `omp_mangle_variant_name`, mutates the declarator in place, and returns the original base name.

- `omp_finish_variant_function(tree, tree, tree)`
  - Validates the variant definition against the base declaration, adds declare-variant attributes, marks the variant as non-public/non-COMDAT, and records the construct selector.

- `c_maybe_parse_omp_decl(tree, tree)`
  - Parses an `omp::decl` attribute token vector if it names `threadprivate`, `groupprivate`, `allocate`, or `declare target`.
  - Builds a synthetic pragma token stream, installs it in `parser->tokens`, sets `parser->in_omp_decl_attribute`, and invokes `c_parser_pragma`.

- `c_parser_omp_declare_target(c_parser *)`
  - Parses `declare target` list, clauses, or deprecated begin-style form.
  - Applies attributes to declared functions/variables, updates offloading state, checks link/to conflicts, and records host/nohost/indirect function attributes.

- `c_parser_omp_begin(c_parser *)`
  - Parses `begin declare target`, `begin declare variant`, and `begin assumes`.
  - Pushes current state onto `current_omp_declare_target_attribute`, `current_omp_declare_variant_attribute`, or `current_omp_begin_assumes`.
  - For unmatched or invalid `begin declare variant` contexts, skips the full begin/end region.

- `c_parser_omp_end(c_parser *)`
  - Parses `end declare target`, `end declare variant`, and `end assumes`.
  - Pops matching state vectors and diagnoses missing or pragma/attribute syntax mismatches.

- `c_parser_omp_declare_mapper(c_parser *, pragma_context)`
  - Parses `declare mapper`, validates file/block scope, mapper name, type, variable, and map clauses.
  - Builds an `OMP_DECLARE_MAPPER` statement and records it under the mapper declaration's `DECL_INITIAL`.

- `c_parser_omp_declare_reduction(c_parser *, pragma_context)`
  - Parses `declare reduction`.
  - Supports operator and identifier reductions, multiple type names, combiner expression, and optional initializer.
  - For multiple types, stores remaining pragma tokens and replays them for each type.
  - Builds synthetic function context and artificial `omp_out`, `omp_in`, `omp_priv`, and `omp_orig` variables to parse and validate combiner/initializer expressions.

- `c_parser_omp_declare(c_parser *, pragma_context)`
  - Dispatches `declare simd`, `declare reduction`, `declare mapper`, `declare target`, and `declare variant`.

- `c_parser_omp_requires(c_parser *)`
  - Parses `requires` clauses, updates global `omp_requires_mask`, rejects duplicates and lexical-order violations after target/offloading/atomic use.

- `c_finish_taskloop_clauses(tree)`
  - Removes invalid taskloop reductions whose stripped element type is zero-sized or variable-sized, emitting diagnostics.

### Transactional Memory and File-Level Parsing

- `c_parser_transaction_attributes(c_parser *)`
  - Parses GNU or standard attributes for transaction constructs.

- `c_parser_transaction(c_parser *, rid)`
  - Parses `__transaction_atomic` and `__transaction_relaxed` statements.
  - Updates `parser->in_transaction`, parses a compound statement, and either finishes the transaction or diagnoses disabled `flag_tm`.

- `c_parser_transaction_expression(c_parser *, rid)`
  - Parses transaction expressions, creates `TRANSACTION_EXPR`, marks relaxed expressions, and restores transaction parser state.

- `c_parser_transaction_cancel(c_parser *)`
  - Parses `__transaction_cancel`, validates `flag_tm`, relaxed/outer/nesting restrictions, and emits `build_tm_abort_call`.

- `c_parse_file(void)`
  - Creates an initial stack parser for possible PCH preprocessing, migrates it to GC storage, initializes EH cleanup support when needed, and parses the translation unit.

- `c_init_preprocess(void)`
  - Creates a minimal parser for preprocessing-time `pragma_lex`.

- `c_parser_parse_rtl_body(c_parser *, char *)`
  - Consumes the braced source region of a `__RTL` function body, tracks nested braces, records source locations, asks the RTL reader to reread that file range, and runs RTL passes.

## Control Flow

The dominant pattern is pragma-specific recursive descent:

1. The main executable construct dispatcher `c_parser_omp_construct` consumes a pragma and switches on `pragma_kind`.
2. Specific parsers parse their clause lists through `c_parser_omp_all_clauses` or specialized clause-list helpers.
3. Standalone structured constructs parse a statement or structured block immediately.
4. Combined constructs append their directive name to `p_name`, OR their allowed clause bits into `mask`, allocate a `C_OMP_CLAUSE_SPLIT_COUNT` array if the caller did not provide one, delegate to the next parser, then wrap the nested result in an outer tree node.
5. When only `flag_openmp_simd` behavior is enabled and full `flag_openmp` is disabled, many OpenMP-only constructs skip to pragma EOL and return no statement, while SIMD-capable combined paths continue.

Several functions temporarily replace the parser token stream:

- `c_finish_omp_declare_simd` replays tokens collected before a function declaration.
- `c_parser_omp_declare_reduction` replays the combiner/initializer tail for each type in a multi-type declaration.
- `c_maybe_parse_omp_decl` synthesizes pragma tokens from an attribute argument.
- `c_parser_omp_metadirective` synthesizes full candidate pragma/body token streams and feeds them back through `c_parser_pragma`.

Error handling generally follows GCC parser style:

- Use `c_parser_error`, `error_at`, `warning_at`, `sorry_at`, or `inform`.
- Recover by skipping to pragma EOL, a closing delimiter, or the end of block/statement.
- Return `NULL_TREE`, `error_mark_node`, or boolean consumed-state depending on caller contract.

## State and Mutations

Important parser-local state:

- `parser->tokens` and `parser->tokens_avail` are saved and replaced during token replay.
- `parser->in_pragma` is set when parsing replayed pragma token buffers.
- `parser->omp_attrs_forbidden_p` is set before parsing bodies of `parallel` and `task`.
- `parser->in_omp_decl_attribute` marks the declaration being processed for `omp::decl`.
- `parser->in_omp_attribute_pragma` tracks attribute-syntax pragma replay and is saved/restored in metadirectives.
- `parser->omp_metadirective_state` carries label and region data while replaying metadirective variants.
- `parser->omp_for_parse_state` is consulted for `omp error at(execution)` intervening-code restrictions.
- `parser->in_transaction` tracks nested transactional-memory scope and attributes.

Important global or function state:

- `omp_requires_mask` records target/offload use and OpenMP `requires` clauses.
- `cfun->has_omp_target` is set after a valid `target`.
- `current_omp_declare_target_attribute`, `current_omp_declare_variant_attribute`, and `current_omp_begin_assumes` behave as stacks for begin/end declarative regions.
- `g->have_offload` and `offload_vars` are updated for declare-target variables/functions when offloading is enabled.
- `the_parser` is initialized and later cleared by `c_parse_file`, and initialized for preprocessing by `c_init_preprocess`.

Tree mutations:

- Clause chains are split, filtered, or rewritten in many parsers.
- `target enter/exit data` rewrite `tofrom` map kinds to directional forms.
- `target` inserts map clauses for `in_reduction`, adjusts map clauses, and removes invalid map kinds.
- `target teams` may wrap host-evaluated clause expressions in `TARGET_EXPR` and inject `OMP_CLAUSE_FIRSTPRIVATE`.
- `threadprivate` sets TLS model and `C_DECL_THREADPRIVATE_P`.
- `declare target`, `declare simd`, and `declare variant` mutate `DECL_ATTRIBUTES`.
- `declare mapper` and `declare reduction` append type-indexed entries to the helper declaration's `DECL_INITIAL`.
- `omp_start_variant_function` mutates the parsed declarator identifier before declaration creation.

## Dependencies

This chunk depends on earlier definitions in `c-parser.cc` and GCC front-end/middle-end APIs, including:

- Token and parser helpers: `c_parser_peek_token`, `c_parser_peek_nth_token`, `c_parser_consume_token`, `c_parser_consume_pragma`, `c_parser_require`, `matching_parens`, `matching_braces`, and skip helpers.
- OpenMP clause parsing: `c_parser_omp_all_clauses`, `c_parser_omp_clause_name`, `c_parser_omp_clause_map`, `c_parser_omp_var_list_parens`, `c_parser_omp_variable_list`, `omp_split_clauses`, and `omp_find_clause`.
- OpenMP body parsing: `c_parser_omp_structured_block`, `c_parser_omp_structured_block_sequence`, `c_parser_omp_for_loop`, `c_parser_omp_for`, `c_parser_omp_loop`, `c_parser_omp_simd`, `c_parser_omp_master`, `c_parser_omp_atomic`, and OpenACC parsers used by `c_parser_omp_construct`.
- Semantic finishers: `c_finish_omp_*`, `c_finish_transaction`, `c_finish_omp_clauses`, `c_omp_instantiate_mappers`, `c_omp_adjust_map_clauses`, and `c_omp_scan_mapper_bindings`.
- Trait/variant support: `omp_lookup_ts_code`, `omp_lookup_tss_code`, `make_trait_selector`, `make_trait_property`, `make_trait_set_selector`, `omp_check_context_selector`, `omp_merge_context_selectors`, `omp_context_selector_matches`, `omp_get_context_selector`, `omp_mark_declare_variant`, `omp_mangle_variant_name`, and `omp_early_resolve_metadirective`.
- GCC tree and declaration APIs: `make_node`, `build_omp_clause`, `build_decl`, `tree_cons`, `build_tree_list`, `TREE_CHAIN`, `DECL_ATTRIBUTES`, `DECL_INITIAL`, `lookup_name`, `comptypes`, `push_scope`, `pop_scope`, `push_stmt_list`, `pop_stmt_list`, `add_stmt`, and compound-statement helpers.
- Built-in and internal function support: `IFN_GOMP_DISPATCH`, `IFN_ASSUME`, `BUILT_IN_GOMP_ERROR`, `BUILT_IN_GOMP_WARNING`.
- Transactional-memory support: `parse_tm_stmt_attr`, `TM_STMT_ATTR_*`, `build_tm_abort_call`, `is_tm_may_cancel_outer`, `TRANSACTION_EXPR`.
- Offload and symbol table APIs: `symtab_node::get`, `varpool_node`, `ENABLE_OFFLOADING`, `offload_vars`.
- RTL parsing support: `read_rtl_function_body_from_file_range` and `run_rtl_passes`.

## Risks and Edge Cases

- The chunk starts inside `c_parser_omp_master`; local variables, initial clause handling, and all entry-side checks for that function are outside the requested range.
- Combined OpenMP parsing relies on caller-provided `p_name` buffers being large enough for the longest recognized combined directive. Several functions use `strcat`.
- Combined directives rely on `cclauses` split arrays; missing initialization discipline in callers would misattach clauses.
- Many parsers mutate clause chains while iterating with pointer-to-chain variables. Incorrect continuation after removal could skip clauses, though this chunk generally updates `pc` carefully.
- `c_parser_omp_dispatch` collects `depend` clauses into a synthetic `OMP_TASK` but does not remove them from `OMP_DISPATCH_CLAUSES`; later consumers must understand whether duplicated visibility is intentional.
- `c_parser_omp_dispatch_body` only accepts a limited assignment/call shape and manually reconstructs assignment expressions. More complex valid expressions may require cross-checking with OpenMP dispatch rules outside this chunk.
- Target data/enter/exit validation distinguishes invalid map kinds from absence via `map_seen` bit values. Diagnostics and return values differ between forms and can be subtle.
- `c_parser_omp_target` has a `goto check_clauses` path shared by combined and standalone target parsing. The pointer `pc` must be set before the label for all paths.
- Host pre-evaluation for combined `target teams` inserts statements and firstprivate clauses while walking clauses; downstream gimplification assumes that exact shape.
- `declare simd`/`declare variant`, `declare reduction`, `omp::decl`, and metadirective parsing all replace `parser->tokens`. Every path must restore parser state; early `goto fail` and diagnostic paths are high-risk.
- `c_finish_omp_declare_variant` temporarily mutates `TYPE_ARG_TYPES(base_type)` for `append_args` compatibility checking, then restores it. Any premature return in that window would corrupt type state; the current code restores before checking `fail`.
- `begin declare variant` can skip entire source regions with `c_parser_skip_to_pragma_omp_end_declare_variant` if the selector cannot match. That affects later declaration visibility.
- `declare reduction` creates temporary synthetic function contexts and frees `cfun->language`; incorrect cleanup would affect nested function parsing.
- `c_parser_omp_assumption_clauses` initializes bitmap obstack state but does not visibly release bitmap resources in this chunk; ownership may be global/default-obstack based.
- `c_parser_omp_metadirective` only skips the pragma on parse error and intentionally does not skip the body. Callers must remain synchronized.
- `groupprivate` is parsed but unsupported, emitting `sorry_at`; future code must complete conflict checks with implied declare-target semantics.
- Transaction parsing restores `parser->in_transaction` after parsing bodies/expressions; parse errors inside expressions still need to reach restoration paths.
- `c_parser_parse_rtl_body` assumes opening and closing braces are on separate lines from RTL content and rereads file ranges from source locations.

## Unresolved Cross-Chunk References

- Full implementation and entry behavior for `c_parser_omp_master` begins before line 25822.
- Earlier OpenMP parsers used here but not defined in this chunk include `c_parser_omp_for`, `c_parser_omp_loop`, `c_parser_omp_simd`, `c_parser_omp_atomic`, `c_parser_omp_critical`, and the OpenACC parsers.
- Clause mask definitions and clause parser internals for many clauses are outside this chunk.
- Definitions of `c_omp_directives`, directive categorization, pragma-kind registration, and OpenMP attribute state structs are outside this chunk.
- Finishers such as `c_finish_omp_parallel`, `c_finish_omp_task`, `c_finish_omp_ordered`, and target/map semantic helpers are outside this chunk.
- The parser call sites that invoke `c_finish_omp_declare_simd`, `omp_start_variant_function`, and `omp_finish_variant_function` are outside this range.
- `c_parser_translation_unit`, declaration parsing, function parsing, and statement parsing machinery called by the file-level entry points are outside this chunk.
- Generated GC metadata from `gt-c-c-parser.h` is included at the end but not visible in this source slice.


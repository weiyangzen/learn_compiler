# Research: sources/gcc/gcc/cp/parser.cc

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_223a8a8c0962_0001: lines 1-8403
- chunk_3749aeb8ec1b_0002: lines 8404-16424
- chunk_a1eb9b11adf5_0003: lines 16425-24621
- chunk_c720ada7ee99_0004: lines 24622-32633
- chunk_d493b73f7c91_0005: lines 32634-41041
- chunk_dcdda64dbc8d_0006: lines 41042-50000
- chunk_84ac5e441683_0007: lines 50001-57877

## Synthesized Findings

### chunk_223a8a8c0962_0001 lines 1-8403

# Chunk Research: chunk_223a8a8c0962_0001

Source path: `sources/gcc/gcc/cp/parser.cc`
Line range: 1-8403

## Scope

This chunk is the opening and early implementation portion of GCC's C++ parser. It defines the parser/lexer bridge for C++ tokens, parser debugging helpers, token buffering and tentative parsing infrastructure, declarator allocation helpers, parser-wide prototype surface, translation-unit entry control, literal/user-defined-literal parsing, fold-expression parsing, C++26 pack indexing and reflection splice parsing, primary-expression parsing, id-expression parsing, nested-name-specifier parsing, and the boundary helper that detects GNU compound literals.

The chunk ends immediately after `cp_parser_compound_literal_p` and before the main `cp_parser_postfix_expression` implementation. Many APIs declared here are implemented in later chunks.

## Major API Surface

### Token and Parser Classification

- `enum non_integral_constant` classifies constructs invalid in integral constant expressions: floats, `this`, function-name pseudo variables, `va_arg`, casts, `typeid`, calls, increment/decrement, array/member access, address operators, `new/delete`, overloaded operators, assignments, comma, constructors, and transaction expressions.
- `enum name_lookup_error` controls tailored diagnostics for failed or wrong-kind name lookup.
- `enum required_token` enumerates parser expectations used by `cp_parser_require` and diagnostics, including punctuation, keywords, statement categories, class-key classes, transaction keywords, and `co_yield`.
- `type_id_in_expr_sentinel` temporarily flips `parser->in_type_id_in_expr_p` while parsing type-ids in expression contexts such as `__builtin_va_arg`.
- `cp_unevaluated` RAII increments/decrements global `cp_unevaluated_operand` and `c_inhibit_evaluation_warnings`.

### Lexer APIs

The lexer API mediates between libcpp/C-family lexing and parser token consumption:

- Construction/destruction: `cp_lexer_alloc`, `cp_lexer_new_main`, `cp_lexer_new_from_tokens`, `cp_lexer_destroy`.
- Positioning: `cp_lexer_token_position`, `cp_lexer_token_at`, `cp_lexer_set_token_position`, `cp_lexer_previous_token_position`, `cp_lexer_previous_token`, `cp_lexer_safe_previous_token`.
- Lookahead and classification: `cp_lexer_peek_token`, `cp_lexer_peek_nth_token`, `cp_lexer_next_token_is`, `cp_lexer_next_token_is_not`, `cp_lexer_next_token_is_keyword`, `cp_lexer_nth_token_is`, `cp_lexer_nth_token_is_keyword`, `cp_lexer_next_token_is_decl_specifier_keyword`, `cp_lexer_next_token_is_decltype`, `cp_lexer_peek_trait`, `cp_lexer_peek_trait_expr`, `cp_lexer_peek_trait_type`.
- Consumption and mutation: `cp_lexer_consume_token`, `cp_lexer_purge_token`, `cp_lexer_purge_tokens_after`.
- Tentative token saving: `cp_lexer_save_tokens`, `cp_lexer_commit_tokens`, `cp_lexer_rollback_tokens`, plus `saved_token_sentinel`.
- Diagnostics/debugging: `cp_lexer_dump_tokens`, `cp_lexer_debug_tokens`, `cp_lexer_print_token`, `cp_lexer_start_debugging`, `cp_lexer_stop_debugging`, `debug(cp_token*)`, `debug(vec<cp_token>*)`.
- Pragmas: `cp_parser_pragma_kind`, `cp_lexer_handle_early_pragma`, `cp_parser_skip_to_pragma_eol`, `cp_parser_require_pragma_eol`, `cp_parser_skip_to_pragma_omp_end_declare_variant`.

`cp_lexer_new_main` is the main token-buffer builder. It pulls the first preprocessor token before allocating GC objects so an initial PCH pragma can be handled safely, constructs `the_parser` early for early pragma handlers, buffers all remaining tokens up to EOF, handles module token filtering, compacts long comma-separated byte sequences into `CPP_EMBED`, performs early pragma dispatch for pragma EOL tokens, sets an EOF location just after the preceding token, enables libcpp-location override, runs macro checking, and resets target pragma state for later normal processing.

`cp_lexer_get_preprocessor_token` wraps `c_lex_with_flags`, initializes all `cp_token` fields, tracks implicit `extern "C"` regions via `pending_lang_change`, converts identifiers to `CPP_KEYWORD` when appropriate, emits future-keyword compatibility warnings, and maps Objective-C `@name` tokens to Objective-C-specific RID keywords.

### Parser Construction and State APIs

- `cp_parser_new` allocates a GC parser, initializes the binary-operator lookup table, creates the root parser context, sets default parsing flags, initializes unparsed function queues, and clears OpenMP/OpenACC/implicit-template/constrained-type state.
- `cp_parser_push_lexer_for_tokens` and `cp_parser_pop_lexer` manage a stacked lexer for delayed parsing of cached token ranges, such as in-class member bodies and default arguments.
- `cp_parser_context_new` allocates parser contexts from a free list when possible and threads context stacks while propagating member-object context.
- `push_unparsed_function_queues` and `pop_unparsed_function_queues` manage queues for default arguments, delayed member function bodies, NSDMIs, noexcepts, and contracts.
- `cp_parser_translation_unit` is the top-level parse driver for this chunk. It initializes the declarator obstack, `cp_error_declarator`, and `no_parameters`, pushes access-check deferral state, tracks C++20 module-region state, toggles implicit `extern "C"` language context from token flags, dispatches top-level module/import declarations, parses ordinary top-level declarations, finalizes OpenMP begin-declare-variant mappings, notifies the analyzer, destroys the lexer, and asserts declarator-obstack cleanup.

### Declarator and Parameter Builders

The chunk defines the parser-local syntactic declarator allocation model:

- `clear_decl_specs`
- `alloc_declarator`
- `make_declarator`
- `make_id_declarator`
- `make_pointer_declarator`
- `make_reference_declarator`
- `make_ptrmem_declarator`
- `make_call_declarator`
- `make_array_declarator`
- `declarator_can_be_parameter_pack`
- `make_parameter_declarator`
- `function_declarator_p`
- `cp_parser_make_indirect_declarator`

Declarators are allocated on `declarator_obstack`, not ordinary GC storage. Wrapper builders propagate `id_loc` and `parameter_pack_p` from nested targets, then clear the nested pack marker so pack ownership is associated with the outer declarator node.

### Diagnostics, Error Recovery, and Tentative Parsing

The error and recovery API in this chunk includes:

- `cp_parser_error_1`, `cp_parser_error`, `cp_parser_required_error` (prototype only here), `cp_parser_name_lookup_error`, `cp_parser_simulate_error`.
- Conflict marker detection through `cp_lexer_peek_conflict_marker`.
- Missing-token/fix-it support via `get_required_cpp_ttype`, `get_matching_symbol`, and `maybe_suggest_missing_token_insertion`.
- Invalid type/name diagnostics through `cp_parser_check_type_definition`, `cp_parser_check_for_definition_in_return_type`, `cp_parser_check_for_invalid_template_id`, `cp_parser_non_integral_constant_expression`, `cp_parser_diagnose_invalid_type_name`, and `cp_parser_parse_and_diagnose_invalid_type_name`.
- Recovery scanners: `cp_parser_skip_to_closing_parenthesis_1`, `cp_parser_skip_to_closing_parenthesis`, `cp_parser_skip_to_end_of_statement`, `cp_parser_consume_semicolon_at_end_of_statement`, `cp_parser_skip_to_end_of_block_or_statement`, `cp_parser_skip_to_closing_brace`, and pragma-specific skipping helpers.
- Tentative parse helpers declared here and partly used here: `cp_parser_parse_tentatively`, `cp_parser_commit_to_tentative_parse`, `cp_parser_commit_to_topmost_tentative_parse`, `cp_parser_abort_tentative_parse`, `cp_parser_parse_definitely`, `cp_parser_parsing_tentatively`, `cp_parser_uncommitted_to_tentative_parse_p`, `cp_parser_error_occurred`.
- `cp_parser_start_tentative_firewall`, `cp_parser_end_tentative_firewall`, and `tentative_firewall` isolate nested tentative parsing effects when parsing statement expressions, decltype/template-id side effects, and other reparsed constructs.

`cp_parser_error_1` has several special paths before ordinary parse errors: it rejects pragmas in invalid positions, diagnoses unexpected module directives and skips their logical lines, recognizes common version-control conflict markers at column 1, adds fix-it hints for missing tokens, adds secondary ranges for unmatched open tokens, and suggests missing standard headers for adjacent string-literal-plus-known-macro names.

### Literals and User-Defined Literals

Literal parsing APIs implemented here:

- `cp_parser_identifier`
- `cp_parser_string_literal_common`
- `cp_parser_string_literal`
- `cp_parser_userdef_string_literal`
- `cp_parser_unevaluated_string_literal`
- `lookup_literal_operator`
- `cp_parser_userdef_char_literal`
- `make_char_string_pack`
- `make_string_pack`
- `cp_parser_userdef_numeric_literal`
- `finish_userdef_string_literal`

`cp_parser_string_literal_common` handles adjacent string literal concatenation, user-defined suffix consistency, encoding-prefix conflict diagnostics, optional translation to execution character set, unevaluated strings, wide-string allowance, source range construction, string-concatenation database recording, final array-type assignment, `fix_string_type`, and optional lookup of a user-defined literal operator.

User-defined numeric literal lookup proceeds in standard order: exact cooked argument, raw `const char*`, then template literal operator with a `char...` pack. If none is found, it contains special C++14 complex literal diagnostics and fallback to GNU imaginary suffix semantics where permitted.

### Expressions, Reflection, Pack Indexing, and IDs

Implemented expression-prefix APIs:

- Fold operators and expressions: `cp_parser_fold_operator(cp_token*)`, `is_binary_op`, `cp_parser_fold_operator(cp_parser*)`, `cp_parser_fold_expression`.
- Pack indexing: `cp_parser_next_tokens_are_pack_index_p`, `cp_parser_pack_index`.
- Reflection splice detection/parsing: `cp_parser_next_tokens_start_splice_type_spec_p`, `cp_parser_next_tokens_can_start_splice_scope_spec_p`, `cp_parser_splice_specifier`, `cp_parser_splice_type_specifier`, `cp_parser_splice_expression`, `cp_parser_splice_scope_specifier`, `cp_parser_skip_entire_splice_expr`, `cp_parser_splice_spec_is_nns_p`, `cp_parser_nth_token_starts_splice_without_nns_p`.
- Primary expressions: `cp_parser_primary_expression` overloads.
- ID parsing: `missing_template_diag`, `cp_parser_id_expression`, `cp_parser_unqualified_id`.
- Nested names and scopes: `cp_parser_nested_name_specifier_opt`, `cp_parser_nested_name_specifier`, `cp_parser_qualifying_entity`.
- Boundary helper: `cp_parser_compound_literal_p`.

`cp_parser_primary_expression` is the main expression control hub in this chunk. It handles ordinary literals, user-defined literals, string literals, parenthesized expressions, GNU statement expressions, fold expressions, Objective-C++ message ambiguity, lambdas, reflection splice expressions, Objective-C strings, booleans, `nullptr`, `__null`, `this`, function-name pseudo variables, `__builtin_va_arg`, C23 `va_start`, `__builtin_offsetof`, requires-expressions, Objective-C operators, invalid OpenMP `omp_all_memory`, template-declaration misuse at block scope, and ordinary id-expressions. It updates `cp_id_kind`, constant-expression flags, location wrappers/ranges, and suppresses ADL-related id-kind after parenthesization as required by DR 705.

`cp_parser_id_expression` and `cp_parser_unqualified_id` split qualified and unqualified name handling. They recognize global `::`, nested-name-specifiers, optional `template`, template-ids, operators, conversion/destructor names, literal-operator IDs, computed/splice type names, and C++26 pack-index expressions. They preserve parser scope fields for callers rather than always creating `SCOPE_REF`s.

`cp_parser_nested_name_specifier_opt` repeatedly parses components ending in `::`, handles pre-parsed `CPP_NESTED_NAME_SPECIFIER` tokens, accepts `template`, `CPP_TEMPLATE_ID`, `decltype`, splice scope specifiers, typo-corrects `:` to `::` in qualified names, tentatively parses optional components, caches successful tentative parses into a single `CPP_NESTED_NAME_SPECIFIER` token with deferred access checks, and diagnoses wrong entities such as function template-ids, concept-ids, and variable template-ids in nested-name-specifiers.

## Control Flow

### Startup and Main Lexing

1. `cp_lexer_new_main` reads the first token and handles initial pragma/PCH state before allocating a parser-owned lexer.
2. It allocates the token vector, optionally installs module-token filtering, creates `the_parser`, then loops until EOF.
3. Each token is optionally passed to module token processing and analyzed for raw byte-list compaction into `CPP_EMBED`.
4. Early pragmas are handled immediately at `CPP_PRAGMA_EOL`; module directives are excluded from early pragma scanning.
5. The loop appends a fresh token slot and asks `cp_lexer_get_preprocessor_token` to fill it.
6. EOF location and lexer begin/end pointers are finalized; module filtering is torn down.
7. Later preprocessor diagnostics switch to compiler location logic, macro checks run, target pragma state is reset, and the lexer is returned.

### Translation Unit Parsing

1. `cp_parser_translation_unit` initializes parser-only declarator storage and access-check state.
2. Module state begins as `MP_FIRST` for named module parsing when modules are enabled and the input is not a header module.
3. It loops over tokens until EOF.
4. If a token enters/exits an implicit `extern "C"` region, it pushes or pops the language context.
5. For module builds, top-level `export module`, `module`, and `import` lines are dispatched and may update the `module_parse` state.
6. Once the named-module import portion is passed, `MP_PURVIEW_IMPORTS`/`MP_PRIVATE_IMPORTS` transition into their ordinary purview states.
7. A stray top-level `}` emits "expected declaration", consumes it, and consumes a following semicolon if present.
8. All other cases call `cp_parser_toplevel_declaration`, whose implementation is outside this chunk.
9. After EOF, delayed OpenMP variant mappings are finalized, the analyzer hook is called if enabled, the lexer is destroyed, and the declarator obstack base is checked.

### Tentative Parsing and Caching

The parser uses nested `cp_parser_context` frames and lexer saved-token stacks to parse ambiguous grammar alternatives. This chunk shows three important caching patterns:

- `saved_token_sentinel` saves and automatically commits or rolls back token positions.
- `cp_parser_start_tentative_firewall`/`cp_parser_end_tentative_firewall` isolate statement-expression parses and replace successfully parsed token ranges with `CPP_PREPARSED_EXPR`.
- `cp_parser_nested_name_specifier_opt` replaces a successful tentative nested-name-specifier sequence with one `CPP_NESTED_NAME_SPECIFIER` token containing a `tree_check` payload and deferred access checks.

These caches reduce duplicate diagnostics and repeated lookup work during reparsing, but depend on precise token purging and side-effect isolation.

### Error Recovery

Most recovery helpers are depth-aware scanners:

- Parenthesis recovery tracks paren, brace, square, and conditional-operator depth; can stop early at an alternate token such as comma.
- Statement recovery consumes until an unnested semicolon or a block boundary, with special handling for GNU implicit function template state.
- Block-or-statement recovery tracks brace nesting and, for OpenMP metadirectives, parenthesis nesting around `for` statements.
- Pragma recovery consumes through `CPP_PRAGMA_EOL`, resets `in_pragma`, and can pop an OpenMP attribute pragma lexer when it reaches EOF.

Module directives and pragmas are deliberately skipped as control lines during recovery so malformed code does not cascade into unrelated parse contexts.

### Expression Prefix Parsing

Primary-expression control flow begins by peeking the next token:

- Literal tokens either return a wrapped `cp_expr`, invoke UDL handling, reject fixed-point literals, or trigger integral-constant-expression diagnostics.
- `(` dispatches to GNU statement expression when followed by `{`, otherwise parses a parenthesized expression and optionally a fold expression.
- `[` tentatively tries Objective-C++ message syntax before lambda parsing in Objective-C++ mode.
- `[:` and `template [:` dispatch to reflection splice expressions.
- Keywords branch to booleans/null literals, `this`, operator IDs, pseudo function-name variables, builtins, requires-expressions, Objective-C++ expressions, and errors.
- Names, `::`, `CPP_TEMPLATE_ID`, and `CPP_NESTED_NAME_SPECIFIER` dispatch to id-expression parsing, lookup, Objective-C++ ivar/class component handling, local-variable-forbidden checks, `finish_id_expression`, and optional C++26 pack indexing.

The function is sensitive to parser flags such as `address_p`, `cast_p`, `template_arg_p`, `decltype_p`, `integral_constant_expression_p`, `greater_than_is_operator_p`, `in_template_argument_list_p`, `translate_strings_p`, `local_variables_forbidden_p`, and `context->object_type`.

## State and Data Dependencies

### Parser and Lexer State

Important mutable state introduced or used in this chunk:

- Global lexer/parser state: `cp_lexer_debug_stream`, `the_parser`.
- Constant-expression state: `cp_unevaluated_operand`, `parser->integral_constant_expression_p`, `parser->allow_non_integral_constant_expression_p`, `parser->non_integral_constant_expression_p`.
- Reflection state: `cp_preserve_using_decl`, `flag_reflection`, splice-specific tree state.
- Scope state: `parser->scope`, `parser->object_scope`, `parser->qualifying_scope`, `parser->context->object_type`.
- Token state: `cp_token::type`, `keyword`, `u.value`, `u.tree_check_value`, `location`, `flags`, `implicit_extern_c`, `main_source_p`, `purged_p`, `error_reported`, `tree_check_p`.
- Lexer stack state: `lexer->next_token`, `last_token`, `buffer`, `saved_tokens`, `next`, `in_pragma`, `in_omp_attribute_pragma`.
- Module state: `module_parse` values and `module_token_cdtor`/`module_token_lang` filter handles.
- Declarator storage: `declarator_obstack`, `cp_error_declarator`, `no_parameters`.
- Delayed parse queues: `parser->unparsed_queues` and queue macros for default args, definitions, NSDMIs, noexcepts, and contracts.
- OpenMP/OpenACC parser state: `parser->omp_declare_simd`, `parser->oacc_routine`, `parser->omp_begin_declare_variant_map`, `parser->omp_array_section_p`.
- Implicit template state: `fully_implicit_function_template_p`, `auto_is_implicit_function_template_parm_p`, `implicit_template_parms`, `implicit_template_scope`.

### External Dependencies

This chunk relies heavily on GCC frontend infrastructure:

- Lexing/preprocessing: `c_lex_with_flags`, `parse_in`, `line_table`, libcpp token kinds, `cpp_interpret_string`, `cpp_get_options`, PCH and macro-checking hooks.
- Trees and allocation: `tree`, `cp_expr`, `ggc_*`, `vec`, `obstack`, `TREE_CODE`, `TREE_TYPE`, `TREE_STRING_*`, `build_*`, `make_node`, `RAW_DATA_*`.
- C++ semantic helpers: name lookup, `finish_id_expression`, `finish_call_expr`, `finish_this_expr`, `make_typename_type`, `complete_type`, `dependent_scope_p`, `dependent_type_p`, `make_pack_expansion`, `make_pack_index`, fold-expression finishers, literal operator lookup support, CTAD/template placeholder checks.
- Diagnostics: `error_at`, `pedwarn`, `warning_at`, `inform`, `c_parse_error`, `gcc_rich_location`, fix-it insertion/replacement helpers, fuzzy lookup hints, known-header hints.
- Modules: `modules_p`, `header_module_p`, `module_token_cdtor`, `module_token_lang`, `cp_parser_module_declaration`, `cp_parser_import_declaration`.
- Objective-C++: `c_dialect_objc`, Objective-C token RIDs, Objective-C expression/message helpers, ivar/class component lookup.
- OpenMP/OpenACC: pragma kinds, declare-simd/routine state, begin/end declare variant handling.
- Analyzer: `ana::translation_unit`, `ana::on_finish_translation_unit`.

## Risks and Fragile Areas

- `cp_lexer_new_main` compacts numeric byte lists into `CPP_EMBED` by rewriting token-vector slots. Off-by-one errors here can corrupt token order, locations, or raw data ownership.
- Tokens are purged in place rather than removed. Every lookahead and rollback path must skip `purged_p` tokens correctly; direct pointer arithmetic is common and fragile.
- `cp_lexer_new_from_tokens` temporarily overwrites the final cached token with EOF and restores it in `cp_lexer_destroy`. Incorrect destruction or nested lexer handling can leak mutated token kinds into delayed parsing.
- Tentative parsing uses context stacks, lexer saved-token stacks, deferred access-check stacks, and token replacement. A commit/rollback mismatch can duplicate diagnostics, lose access checks, or permanently hide tokens.
- Early pragma handling temporarily installs `lexer->next_token`/`last_token` over the just-buffered pragma range while `the_parser` already exists. This depends on the invariant that no normal parser token position is active yet.
- `cp_parser_error_1` consumes conflict-marker and pragma/module tokens from an error path, so callers must not assume diagnostics are side-effect-free.
- Scope fields (`scope`, `object_scope`, `qualifying_scope`, `context->object_type`) are intentionally cleared/restored in splice, destructor, id, and nested-name parsing. Missing restoration would misdirect later lookup.
- Primary-expression parsing does semantic work such as UDL operator lookup, Objective-C ivar preference, constant-expression diagnostics, and `finish_id_expression`; it is not purely syntactic despite the parser overview.
- C++ standard-version gates are scattered through expression parsing: C++14 `~auto`, C++17 fold expressions and CTAD hints, C++20 module/concepts diagnostics, and C++26 pack indexing/reflection.
- Reflection splice parsing is feature-flagged by `-freflection`, but the code still parses enough structure to diagnose and may manipulate scopes before failing.
- `cp_parser_nested_name_specifier_opt` mutates a `:` token into `CPP_SCOPE` for typo correction. This is useful for recovery but means later logic sees a token type not produced directly by the lexer.
- The translation-unit parser toggles implicit `extern "C"` based on token flags and asserts EOF reset. Bad token flagging from the lexer can unbalance language context.
- `literal_integer_zerop` appears immediately after the requested range and may be relevant to consumers reading the postfix-expression chunk; this chunk stops before that helper and the rest of postfix parsing.

## Unresolved Cross-Chunk References

Many prototypes declared in this chunk are implemented later in `parser.cc`, including:

- Declaration parsing: `cp_parser_toplevel_declaration`, `cp_parser_declaration`, `cp_parser_block_declaration`, `cp_parser_simple_declaration`, `cp_parser_decl_specifier_seq`, type specifier parsers, namespace/using/asm/static-assert/decomposition parsers.
- Declarator parsing: `cp_parser_init_declarator`, `cp_parser_declarator`, `cp_parser_direct_declarator`, `cp_parser_ptr_operator`, parameter/default-argument/function-body/initializer parsers.
- Class/template parsing: `cp_parser_class_name`, class heads/members/base clauses, conversion/operator parsers, template declarations and template argument parsing.
- Statement parsing: `cp_parser_statement`, compound/selection/iteration/jump/declaration statements, range-for helpers, expansion statements.
- Exception/asm/attribute/concepts/transactions/coroutines/contracts/pragma/Objective-C++ parsers.
- Lookup and semantic utility routines: `cp_parser_lookup_name`, `cp_parser_global_scope_opt`, `cp_parser_optional_template_keyword`, `cp_parser_pre_parsed_nested_name_specifier`, `cp_parser_cache_group`, `cp_parser_cache_defarg`, requirement helpers, `cp_parser_require`, `cp_parser_required_error`, `cp_parser_allow_gnu_extensions_p`, `cp_parser_skip_balanced_tokens`, OpenMP loop helpers.
- The implementations of `cp_parser_parse_tentatively`, commit/abort/definite parse, and parser context free-list recycling are outside this chunk, even though their behavior is central to code shown here.
- `cp_parser_postfix_expression` begins immediately after this chunk; callers of `cp_parser_primary_expression`, `cp_parser_compound_literal_p`, splice member-access support, and `literal_integer_zerop` are primarily in that next region.

## Summary

This chunk establishes the C++ parser's operating substrate: complete token buffering from libcpp, token lookahead/mutation/rollback, parser context stacks, declarator allocation, top-level translation-unit flow, detailed diagnostics and recovery, and the first large expression parsing layer. It is highly stateful and intentionally blends syntactic parsing with early semantic hooks for lookup, literal operators, modules, Objective-C++, OpenMP/OpenACC, analyzer integration, C++26 reflection, and pack indexing.


### chunk_3749aeb8ec1b_0002 lines 8404-16424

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


### chunk_a1eb9b11adf5_0003 lines 16425-24621

# Chunk Research: chunk_a1eb9b11adf5_0003

Source path: `sources/gcc/gcc/cp/parser.cc`
Line range: 16425-24621

## Scope

This chunk covers a large central segment of GCC's C++ parser. It begins in the tail of `cp_parser_iteration_statement`, then covers range/expansion loop helpers, jump statements, scoped statement helpers, C++20 module/import/export parsing, top-level and block declarations, simple declarations and structured bindings, decl-specifier parsing, linkage/static assertions/`decltype`, conversion and operator names, constructor member-initializers, template declarations/parameters/template-ids/template-arguments, explicit instantiation/specialization, type-specifiers, enum parsing, namespace parsing, and the beginning of `cp_parser_using_declaration`.

The first line is not a function boundary: it is the end of an iteration-statement branch. The final line also cuts through an incomplete function, stopping after `cp_parser_using_declaration` has only initialized local state and entered its `access_declaration_p` branch.

## APIs and Entry Points

- Tail of `cp_parser_iteration_statement`: visible branches finish `while`, `do while`, and `for` statements by parsing loop bodies, maintaining `parser->in_statement`, using indentation guards, and calling `finish_*_stmt` helpers.
- `cp_parser_init_statement(cp_parser *, tree *)`: parses an init-statement for `for`/range-for contexts as an alias-declaration, simple-declaration, or fallback expression-statement. It detects range-for declarations by suppressing colon-to-scope correction and looking for `:`.
- `cp_parser_expansion_statement(cp_parser *, bool *)`: parses C++26 `template for` expansion statements. It creates template-for scope, parses an optional init statement, range declaration, initializer expression or braced list, body statement, dependent template context, and final `TEMPLATE_FOR_STMT`.
- `cp_parser_jump_statement(cp_parser *, tree &)`: parses `break`, `continue`, `return`, `co_return`, `goto`, and GNU computed goto. It validates the surrounding statement context and handles `musttail` attributes on `return`.
- `cp_parser_declaration_statement(cp_parser *)`: parses a block declaration inside statement context and releases declarator obstack allocations afterward.
- `cp_parser_implicitly_scoped_statement(...)`: parses single dependent statements as implicit compound scopes when needed, with empty-body, misleading-indentation, and multi-statement macro diagnostics.
- `cp_parser_already_scoped_statement(...)`: parses a dependent statement when the caller already created the needed scope, avoiding an extra compound scope for braced bodies.
- `cp_parser_module_name`, `cp_parser_module_partition`: parse dotted module names and colon-prefixed module partitions into `module_state` chains via `get_module`.
- `cp_parser_module_declaration`: parses module-declarations/control-lines, including global module fragment, private module fragment diagnostics, named module/partition declarations, attributes, and `declare_module`.
- `cp_parser_import_declaration`: parses module/header imports, checks global-scope and contiguity rules, parses attributes, rejects invalid post-module include-translated/header-inclusion imports, and calls `import_module`.
- `cp_parser_module_export`: parses braced and unbraced export declarations under modules, updates `module_kind` with `MK_EXPORTING`, and delegates to declaration parsing.
- `maybe_warn_extra_semi`: emits context-sensitive diagnostics for empty declarations at namespace/member/in-class-function-definition positions.
- `cp_parser_declaration_seq_opt`, `cp_parser_declaration`, `cp_parser_toplevel_declaration`: implement the top-level declaration dispatcher, including pragmas, module directives, templates, explicit instantiations/specializations, linkage specifications, namespaces, Objective-C declarations, concept introductions, empty declarations, and block declarations.
- `build_empty_string`, `cp_parser_next_tokens_are_consteval_block_p`, `cp_parser_consteval_block`: support static-assert and C++26 consteval block parsing by converting a consteval lambda-like block into a static assertion.
- `cp_parser_block_declaration`: dispatches block declarations among asm, namespace alias, using forms, label declarations, `static_assert`, consteval block, and simple declarations.
- `cp_parser_simple_declaration`: parses decl-specifier sequences, init-declarator lists, function definitions, structured binding declarations, range-for declarations, OpenMP directive attributes, and auto deduction consistency checks.
- `cp_parser_decomposition_declaration`: parses structured binding declarations, including C++26 packs/attributes and structured bindings in conditions/range-for declarations.
- `cp_parser_decl_specifier_seq`: parses and accumulates decl-specifiers into `cp_decl_specifier_seq`, including storage class, function specifiers, `friend`, `typedef`, `constexpr`, `consteval`, `constinit`, `concept`, `this` parameter specifier, attributes, and type-specifiers.
- `cp_parser_storage_class_specifier_opt`, `cp_parser_function_specifier_opt`: parse optional storage/function specifiers for contexts such as GNU explicit instantiation extensions and decl-specifier lists.
- `cp_parser_linkage_specification`: parses `extern "C"`/other linkage blocks or single declarations, pushes/pops language context, and suppresses module attachment while inside.
- `cp_parser_static_assert`: parses all currently supported `static_assert` forms, including message-less C++17 assertions and C++26 non-string messages.
- `cp_parser_decltype_expr`, `cp_parser_decltype`: parse `decltype(expr)` and `decltype(auto)`, cache parsed `CPP_DECLTYPE` tokens, and preserve deferred access checks.
- `cp_parser_conversion_function_id`, `cp_parser_conversion_type_id`, `cp_parser_conversion_declarator_opt`: parse conversion operator names and their conversion-type-id/declarator.
- `cp_parser_ctor_initializer_opt`, `cp_parser_mem_initializer_list`, `cp_parser_mem_initializer`, `cp_parser_mem_initializer_id`: parse constructor mem-initializer lists, delegating constructors, base/member initializers, pack expansions, old-style GNU base initializers, and dependent mem-initializer ids.
- `cp_parser_operator_function_id`, `cp_literal_operator_id`, `cp_parser_operator`: parse overloaded operator names, including allocation/deallocation, `co_await`, punctuation operators, conditional `?:`, call/subscript, and user-defined literal suffix operators.
- `cp_parser_template_declaration`, `cp_parser_template_parameter_list`, `cp_parser_template_parameter`, `cp_parser_type_parameter`: parse template declarations and parameter lists, including constrained parameters, non-type parameters, template-template parameters, parameter packs, defaults, and requires clauses.
- `get_id_declarator`, `get_unqualified_id`, `cp_parser_check_constrained_type_parm`, `finish_constrained_parameter`, `declares_constrained_type_template_parameter`: local helpers for constrained template parameter parsing.
- `cp_parser_default_type_template_argument`, `cp_parser_default_template_template_argument`: parse default arguments for type and template-template parameters with local-variable/access restrictions.
- `cp_parser_template_id`, `cp_parser_template_id_expr`, `cp_parser_template_name`, `cp_parser_template_argument_list`, `cp_parser_template_argument`: parse template names, template-ids, concept checks, class/alias/function/variable template specializations, argument lists, type/template/non-type arguments, braced C++20 NTTP arguments, and C++26 splice restrictions.
- `cp_parser_explicit_instantiation`, `cp_parser_explicit_specialization`: parse explicit instantiation and specialization forms, including GNU storage/function specifier extensions and C-linkage diagnostics.
- `cp_parser_type_specifier`, `cp_parser_simple_type_specifier`, `cp_parser_placeholder_type_specifier`, `cp_parser_type_name`, `cp_parser_nonclass_name`, `cp_parser_elaborated_type_specifier`: parse built-in, user-defined, placeholder, constrained, `decltype`, `typeof`, trait-yielding, splice, pack-index, class/enum/typename elaborated, and Objective-C protocol-qualified type specifiers.
- `cp_parser_enum_specifier`, `cp_parser_enumerator_list`, `cp_parser_enumerator_definition`: parse enum definitions and opaque enums, scoped enums, underlying types, nested definitions, enumerator lists, trailing attributes, and enumerator constant expressions.
- `cp_parser_namespace_name`, `cp_parser_namespace_definition`, `cp_parser_namespace_body`, `cp_parser_namespace_alias_definition`, `cp_parser_qualified_namespace_specifier`: parse namespace names, nested namespace definitions, inline namespaces, namespace attributes, namespace bodies, and namespace aliases including reflection splice aliases.
- `finish_using_decl`: local helper that creates class-scope `USING_DECL`s or nonmember using declarations.
- Start of `cp_parser_using_declaration`: local initialization for parsing using/access declarations is visible, but the body is incomplete in this chunk.

## Control Flow

The visible iteration-statement tail restores `parser->in_statement` after parsing loop bodies and calls semantic finishers for each loop form. `do while` parses the body first, then requires `while ( expression ) ;`. `for` delegates the header to `cp_parser_for`, then parses an already-scoped body and finishes the statement.

`cp_parser_init_statement` uses tentative parsing to prefer declarations over expressions. It temporarily disables `parser->colon_corrects_to_scope_p`, parses an alias/simple declaration, checks for a following colon to identify range-for syntax, and commits the tentative parse if successful. On failure it falls back to `cp_parser_expression_statement`.

`cp_parser_expansion_statement` has a multi-phase control path: consume `template for`, diagnose dialect, open parens, create template-for scope, optionally parse an init-statement, parse and temporarily hide the range declaration, parse the expansion initializer, restore hidden bindings, close parens, force or synthesize a template context when outside a template, build a `TEMPLATE_FOR_STMT`, parse the body in `IN_EXPANSION_STMT`, close the artificial body/scope levels, normalize decomposition declarations, and either add the statement for later template processing or finish it immediately.

Jump-statement parsing dispatches by keyword. `break` masks out `IN_IF_STMT` and validates switch/iteration/expansion/OpenMP contexts. `continue` validates loop/expansion/OpenMP-for contexts. `return` and `co_return` parse optional expression or braced-init-list; normal returns process `gnu::musttail` and `clang::musttail` attributes before `finish_return_stmt`, while coroutine returns call `finish_co_return_stmt`. `goto` handles constexpr restrictions, GNU computed-goto syntax, ordinary labels, and OpenMP metadirective label mangling.

Declaration dispatch is layered. Top-level declarations first peel off pragmas. `cp_parser_declaration` handles `__extension__`, empty declarations, standalone attribute declarations, obstack setup, prefix attributes before linkage specs, then dispatches by leading token into linkage, templates, explicit instantiation/specialization, module control-lines, namespace definitions, Objective-C, concept-introduced templates, or block declarations. `require_name_decl_p` gates special declarations inside unbraced export/linkage contexts.

Block-declaration dispatch is narrower and statement-aware. It commits tentative declaration parsing for tokens that are certainly declarations in statement contexts (`asm`, `using` forms, attribute-prefixed `asm`/`using namespace`). Otherwise it falls into `cp_parser_simple_declaration`, where the parser first reads decl-specifiers, then loops through init-declarators until semicolon, comma, or range-for colon. Function definitions exit early after finalizing OpenMP declare-simd state; structured bindings are recognized before the ordinary init-declarator loop.

`cp_parser_decl_specifier_seq` is a token loop. It consumes attributes and keyword specifiers, detects constructor declarator ambiguity, delegates unknown specifier-looking tokens to `cp_parser_type_specifier`, records first/middle standard attributes, updates `CP_PARSER_FLAGS_NO_USER_DEFINED_TYPES` after non-cv type-specifiers, and stops when no more specifiers are found.

Module parsing is a small state machine over `module_parse` and global module state. Module declarations are only accepted at global scope, not in header units, and only in first-declaration/global-module-fragment positions except private-fragment cases. Import declarations are rejected once the purview imports are no longer contiguous and also when not at global scope. Export declarations temporarily set `MK_EXPORTING`, then parse either a braced declaration sequence or one unbraced declaration.

`decltype` parsing uses nested tentative parses. It first tries id-expression lookup, then member access, then splice/full expression. The outer `cp_parser_decltype` establishes an unevaluated, warning-suppressed context, prevents type definitions with a custom message, makes `>` an operator within the expression, handles `decltype(auto)`, and then caches the result into the token stream so reparses reuse the type and access checks.

Template-id parsing first avoids lookup unless the token stream can begin a template-id, then parses the template-name under deferred access checks. It creates a tentative firewall around template arguments because argument parsing side effects may need to survive reparses. It handles the `<::` digraph ambiguity, C++20 function-name `<` diagnostics, builds the appropriate representation for class/alias/function/variable/concept/dependent template ids, and may replace the token range with a `CPP_TEMPLATE_ID` cache token during tentative parsing.

Template-argument parsing tries alternatives in standard priority: type-id first, then template-name/id-expression, then pre-C++17 restricted non-type cases, then generalized constant expression or braced-list cases. C++98 `>>` and `>=` ambiguity is specially tracked through `maybe_type_id`. C++26 unparenthesized splice expressions are rejected as template arguments.

Type-specifier parsing first handles class/enum definitions or elaborated forms, cv qualifiers, GNU `__complex__`, and then simple type specifiers. Simple types cover built-ins, target `_FloatN` types, `auto` and abbreviated function-template parameter synthesis, `decltype`, `typeof`, type traits, qualified user-defined types, optional `typename` behavior in type-only contexts, reflection splice type specifiers, pack-index specifiers, CTAD placeholders, concept placeholders, Objective-C protocol refs, and invalid template-id diagnostics.

Enum parsing is tentative until an enum-specifier is confirmed. It parses scoped enum keys and attributes, optional nested-name-specifier, optional underlying type after `:`, then distinguishes enum definitions from opaque enum declarations. Definition flow pushes nested class/namespace scopes as needed, validates enclosing scopes/template instantiation restrictions, starts/continues enum definition state, parses enumerators inside braces, applies trailing GNU attributes, finishes the value list/type, and restores nested scopes.

Namespace parsing supports C++17 nested namespace syntax and C++20 nested inline namespaces. It parses optional topmost `inline`, namespace attributes, a `::`-separated namespace chain, pushes intermediate namespaces before the final brace, rejects attributes/topmost inline on nested definitions, parses a declaration sequence as the body, then pops visibility and all namespace scopes.

## State and Data Mutations

- Parser state fields changed in this chunk include `parser->in_statement`, `parser->colon_corrects_to_scope_p`, `parser->in_unbraced_linkage_specification_p`, `parser->in_unbraced_export_declaration_p`, `parser->innermost_linkage_specification_location`, `parser->integral_constant_expression_p`, `parser->non_integral_constant_expression_p`, `parser->greater_than_is_operator_p`, `parser->auto_is_implicit_function_template_parm_p`, `parser->in_template_argument_list_p`, `parser->type_definition_forbidden_message`, `parser->local_variables_forbidden_p`, `parser->scope`, `parser->qualifying_scope`, `parser->object_scope`, and `parser->num_template_parameter_lists`.
- Global/module state touched includes `in_expansion_stmt`, `processing_template_decl`, `current_template_parms`, `current_binding_level`, `module_kind`, `parse_in`, `current_lang_name`, `processing_specialization`, `processing_explicit_instantiation`, and enum/type definition state such as `TYPE_BEING_DEFINED` and `ENUM_BEING_DEFINED_P`.
- Semantic builders and finishers mutate the GCC tree/symbol world: `begin_template_for_scope`, `start_decl`, `cp_finish_decl`, `cp_finish_decomp`, `finish_expansion_stmt`, `finish_return_stmt`, `finish_co_return_stmt`, `finish_goto_stmt`, `finish_mem_initializers`, `build_enumerator`, `start_enum`, `finish_enum_value_list`, `finish_enum`, `push_namespace`, `pop_namespace`, `do_namespace_alias`, `declare_module`, `import_module`, and `finish_member_declaration`.
- Tentative parsing and token caches mutate lexer state. `cp_parser_template_id` can rewrite a source token to `CPP_TEMPLATE_ID`; `cp_parser_decltype` can rewrite a token to `CPP_DECLTYPE`; both attach `tree_check` values and purge later tokens in the cached token span.
- Access-check state is pushed, popped, or reopened in many ambiguity-sensitive paths: simple declarations, `decltype`, conversion type ids, explicit instantiation, template ids, template defaults, and enum nested-name parsing.
- Declarator allocation state is explicitly managed through `declarator_obstack` high-water marks around declaration parsing.
- Attribute chains are accumulated and sometimes consumed or rewritten in `cp_decl_specifier_seq`, declaration dispatch, static asserts, namespaces, enum definitions, structured bindings, mem-initializers, and using declarations.
- Diagnostic state and dialect flags are read heavily: `cxx_dialect`, `pedantic`, `warn_extra_semi`, `warn_deprecated_literal_operator`, `flag_concepts`, `flag_modules`, `flag_reflection`, `flag_openmp`, `flag_openmp_simd`, `flag_header_unit`, and Objective-C mode.

## Dependencies

This chunk depends on parser infrastructure throughout `parser.cc`: `cp_lexer_peek_token`, `cp_lexer_peek_nth_token`, `cp_lexer_consume_token`, `cp_lexer_next_token_is`, `cp_lexer_next_token_is_keyword`, `cp_parser_require`, `cp_parser_require_keyword`, tentative parse helpers, token purge/cache helpers, skip/recovery helpers, `matching_parens`, `matching_braces`, and token indentation diagnostics.

It depends on semantic C++ front-end APIs outside this range for statement/declaration/type construction: `begin_do_stmt`, `finish_do_stmt`, `cp_parser_for`, `finish_for_stmt`, `finish_break_stmt`, `finish_continue_stmt`, `finish_return_stmt`, `finish_static_assert`, `grokdeclarator`, `start_decl`, `cp_finish_decl`, `xref_tag`, `check_elaborated_type_specifier`, `start_enum`, `finish_enum`, `build_enumerator`, `push_scope`, `pop_scope`, `push_lang_context`, `push_namespace`, `handle_namespace_attrs`, and many others.

It depends on module support APIs and globals: `module_state`, `module_parse`, `get_module`, `declare_module`, `import_module`, `module_has_cmi_p`, `named_module_p`, `module_interface_p`, `module_exporting_p`, `module_purview_p`, `header-unit` state, and `module_kind` bit flags such as `MK_NAMED`, `MK_EXPORTING`, and `MK_ATTACH`.

Template and concepts parsing relies on template machinery outside this chunk: `begin_template_parm_list`, `process_template_parm`, `end_template_parm_list`, `maybe_start_implicit_template`, `finish_template_type`, `lookup_template_function`, `lookup_template_variable`, `build_concept_id`, `build_type_constraint`, `synthesize_implicit_template_parm`, `finish_template_type_parm`, `finish_template_template_parm`, `begin_explicit_instantiation`, `do_type_instantiation`, `do_decl_instantiation`, `begin_specialization`, and `end_specialization`.

Type parsing depends on class/enum/name lookup helpers defined elsewhere: `cp_parser_class_specifier`, `cp_parser_class_name`, `cp_parser_nested_name_specifier_opt`, `cp_parser_global_scope_opt`, `cp_parser_make_typename_type`, `cp_parser_splice_type_specifier`, `cp_parser_pack_index`, `cp_parser_trait`, `cp_parser_type_specifier_seq`, `cp_parser_template_type_arg`, and Objective-C helpers for protocol-qualified types.

The chunk uses GCC tree and diagnostic infrastructure broadly: `tree`, `TREE_CODE`, `TYPE_P`, `DECL_P`, `TYPE_DECL`, `TEMPLATE_DECL`, `OVERLOAD`, `BASELINK`, `TEMPLATE_ID_EXPR`, `error_mark_node`, `auto_diagnostic_group`, `gcc_rich_location`, `warning_at`, `pedwarn`, `permerror`, `sorry`, `inform`, and location construction helpers.

## Risks and Edge Cases

- This chunk contains many ambiguity-resolution paths that intentionally parse tentatively and then mutate the token stream on success. Incorrect cache invalidation around `CPP_TEMPLATE_ID` or `CPP_DECLTYPE` could duplicate diagnostics, preserve stale access checks, or make later reparses observe different tokens.
- `cp_parser_init_statement` and range-for handling rely on temporary suppression of colon correction. Failure to restore `parser->colon_corrects_to_scope_p` would affect later qualified-name diagnostics and range parsing.
- `cp_parser_expansion_statement` manipulates both normal statement scope and synthetic template state even when not already processing a template. Mismatched restoration of `processing_template_decl`, `current_template_parms`, `in_expansion_stmt`, hidden range bindings, or pushed levels would leak state into following declarations.
- Jump statement validation depends on bitmask combinations in `parser->in_statement`. New statement contexts must update the `break`/`continue` switch logic or risk rejecting valid exits or accepting invalid exits from structured OpenMP/expansion regions.
- Module directive parsing treats tokens as pseudo pragmas by setting `parser->lexer->in_pragma`. Error recovery must reach `PRAGMA_EOL`; otherwise subsequent declarations can be misparsed as part of the module control-line.
- `cp_parser_declaration` has several token-lookahead dispatches where language evolution creates conflicts: `export` as old template export versus modules export, `template` followed by reflection splice syntax, namespace alias versus namespace definition, and attribute-prefixed linkage/Objective-C declarations.
- Simple declarations with placeholder types enforce consistency across multiple declarators and distinguish function declarations from variable declarations. Mixed declarator/function-definition cases and range-for declarations have special exits that are easy to regress.
- Structured binding parsing now includes C++26 packs and per-binding attributes. The vector `v` interleaves identifiers and attributes once any attribute appears, so index handling around `first_attr` and `i++` is subtle.
- `decltype` explicitly disables evaluation and changes `greater_than_is_operator_p`. Any early return not restoring these fields would corrupt later parsing; this function has several error exits guarded by cleanup-like manual restoration.
- Template argument parsing has dialect-sensitive behavior for `>>`, `>=`, C++17 generalized NTTPs, C++20 braced NTTPs, and C++26 splice expressions. Misclassification changes whether the same token sequence is parsed as a type or expression.
- Type-specifier parsing assumes that after a non-cv user-defined type specifier, further user-defined type specifiers are disallowed. This is central to resolving declarations like `const int Pc` and can affect constructor declarator recognition.
- Namespace parsing pushes intermediate nested namespaces before validating the final `{`. If brace parsing fails, the function still must pop all pushed namespaces and visibility state.
- Enum parsing pushes class/namespace scopes for out-of-class enum definitions and temporarily marks enclosing classes as being defined. Recovery paths must restore those flags/scopes even after invalid nested-name-specifiers or duplicate enum definitions.
- The visible `cp_parser_using_declaration` body is incomplete in this chunk, so any risks specific to its identifier parsing, pack expansion, or final semantic actions are unresolved here.

## Unresolved Cross-Chunk References

- The beginning of `cp_parser_iteration_statement` and the implementation of `cp_parser_for` are outside this chunk, so the full loop-header state and origin of `ivdep`, `unroll`, `novector`, `if_p`, and `guard_tinfo` are not visible.
- `cp_parser_statement`, `cp_parser_statement_seq_opt`, compound statement parsing, label declarations, and most statement-level dispatch are outside this range but are called by the scoped-statement helpers here.
- The full definitions of module state enums, `module_kind` flags, `parse_in`, and semantic module operations are outside this chunk.
- `cp_parser_template_declaration_after_export`, `cp_parser_single_declaration`, `cp_parser_init_declarator`, `cp_parser_declarator`, `cp_parser_parameter_declaration`, class-specifier parsing, and most declarator machinery are referenced but not defined here.
- Reflection/splice helpers are referenced throughout (`cp_parser_splice_spec_is_nns_p`, `cp_parser_splice_expression`, `cp_parser_splice_type_specifier`, `cp_parser_splice_specifier`, `cp_parser_skip_entire_splice_expr`) but their parsing contracts are outside the chunk.
- OpenMP/OpenACC attribute/directive handlers are called from declaration and linkage paths but their behavior and invariants are not visible here.
- Objective-C++ parsing and protocol reference helpers are referenced but defined elsewhere.
- The rest of `cp_parser_using_declaration` begins after line 24621, so this chunk only documents its setup and `finish_using_decl` helper, not the complete using-declaration grammar handling.


### chunk_c720ada7ee99_0004 lines 24622-32633

# Chunk Research: chunk_c720ada7ee99_0004

Source path: `sources/gcc/gcc/cp/parser.cc`  
Line range: 24622-32633

## Scope And Role

This chunk is a large middle slice of GCC's C++ parser implementation. It starts inside the tail of `cp_parser_using_declaration` and ends at the opening of `cp_parser_yield_expression`, so both boundaries depend on adjacent chunks for complete function bodies.

The covered code parses and semantically wires several major grammar areas:

- using-declarations, `using enum`, alias-declarations, and using-directives.
- asm declarations/statements, including GNU extended asm and asm-goto.
- init-declarators, declarators, direct-declarators, pointer/reference operators, qualifiers, trailing return types, type-ids, and parameter declarations.
- default arguments, function bodies, constructor initializers, and initializer lists.
- class names, class specifiers, class heads, member declarations, pure specifiers, base clauses, and base specifiers.
- deferred parsing for class member default arguments, NSDMIs, `noexcept`, contracts, and in-class member function bodies.
- exception specifications, try/function-try blocks, handlers, exception declarations, and throw-expressions.

## APIs And Entry Points

Visible parser entry points and helper APIs in this chunk include:

- `cp_parser_using_enum`: parses C++20 `using enum E;`, validates dialect, dependent/non-enum/incomplete/opaque enum cases, and introduces each enumerator via `finish_using_decl`.
- `cp_parser_alias_declaration`: parses `using name = type-id;`, builds typedef-style decl specifiers, handles alias templates, class-scope fields via `grokfield`, namespace/block scope via `start_decl`, and returns the `TYPE_DECL` or primary `TEMPLATE_DECL`.
- `cp_parser_using_directive`: parses attributes plus `using namespace ...;`, including C++ splice specifier support, then calls `finish_using_directive`.
- `cp_parser_asm_string_expression` and `cp_parser_asm_definition`: parse asm string operands and full asm declarations/statements, including qualifiers `volatile`, `inline`, `goto`, operand lists, clobbers, labels, constexpr-function diagnostics, top-level asm finalization, and ignored attribute warnings.
- `cp_parser_init_declarator`: central declaration parser for one init-declarator or function definition. It parses the declarator, optional asm spec, attributes, initializer or function body, performs access checks, creates declarations through `start_decl`/`grokfield`, handles OpenMP/OpenACC late attributes, implicit function templates, range-for declarations, and `auto` result propagation.
- `cp_parser_declarator`, `cp_parser_direct_declarator`, `cp_parser_ptr_operator`: recursively build `cp_declarator` trees for pointer/reference/member-pointer, arrays, functions, parenthesized declarators, id declarators, parameter packs, attributes, cv/ref/transaction qualifiers, exception specs, trailing returns, requires clauses, virtual specifiers, and function contracts.
- Qualifier helpers: `cp_parser_cv_qualifier_seq_opt`, `cp_parser_ref_qualifier_opt`, `cp_parser_tx_qualifier_opt`, `cp_parser_virt_specifier_seq_opt`, `cp_parser_class_property_specifier_seq_opt`.
- `inject_this_parameter`, `parsing_nsdmi`, `parsing_function_declarator`, `inject_parm_decls`, `pop_injected_parms`: scope-state helpers for delayed parsing contexts where `this` or parameters must be visible.
- `cp_parser_late_return_type_opt`, `cp_parser_declarator_id`, `cp_parser_type_id_1`, and wrappers `cp_parser_type_id`, `cp_parser_template_type_arg`, `cp_parser_trailing_type_id`: parse type-id forms, template type arguments, trailing return types, and invalid `auto` cases.
- Parameter parsing APIs: `cp_parser_type_specifier_seq`, `function_being_declared_is_template_p`, `cp_parser_parameter_declaration_clause`, `cp_parser_parameter_declaration_list`, `cp_parser_parameter_declaration`, `cp_parser_default_argument`.
- Initializer APIs: `cp_parser_initializer`, `cp_parser_initializer_clause`, `cp_parser_braced_list`, square-bracket skipping helpers, `cp_parser_array_designator_p`, and `cp_parser_initializer_list`.
- Class parsing APIs: `cp_parser_class_name`, `cp_parser_class_specifier`, `cp_parser_class_head`, `cp_parser_class_key`, `cp_parser_type_parameter_key`, `cp_parser_member_specification_opt`, `cp_parser_member_declaration`, `cp_parser_pure_specifier`, `cp_parser_constant_initializer`, `cp_parser_base_clause`, `cp_parser_base_specifier`.
- Exception APIs: `cp_parser_save_noexcept`, `cp_parser_late_noexcept_specifier`, `noexcept_override_late_checks`, `cp_parser_noexcept_specification_opt`, `cp_parser_exception_specification_opt`, `cp_parser_type_id_list`, `cp_parser_try_block`, `cp_parser_function_try_block`, `cp_parser_handler_seq`, `cp_parser_handler`, `cp_parser_exception_declaration`, `cp_parser_throw_expression`.

OpenMP-specific helpers in this chunk are `omp_start_variant_function`, `omp_finish_variant_function`, and `omp_maybe_record_variant_base`, which support `begin declare variant` by mangling variant definitions and later attaching base/variant attributes.

## Control Flow

The chunk is mostly recursive-descent parsing with heavy tentative parsing:

1. Declaration-oriented callers enter `cp_parser_init_declarator` or `cp_parser_member_declaration`.
2. Declarators are parsed recursively by first trying a pointer operator in `cp_parser_declarator`; if absent, parsing proceeds through `cp_parser_direct_declarator`.
3. `cp_parser_direct_declarator` loops over postfix declarator suffixes: parameter lists, arrays, parenthesized nested declarators, and ids. It uses tentative parsing to disambiguate declarations from expressions, especially for vexing parse cases and abstract declarators.
4. Once an init-declarator is committed, non-member declarations call `start_decl`, then parse an initializer if present, then call `cp_finish_decl`. Member declarations usually defer completion through `grokfield`, `finish_member_declaration`, or specialized static-member paths.
5. Function definitions short-circuit normal initializer parsing. Non-member definitions call `cp_parser_function_definition_from_specifiers_and_declarator`; member definitions are saved by `cp_parser_save_member_function_body` for late parsing.
6. Class parsing begins with `cp_parser_class_specifier`, which parses the class head, enters class-definition state, parses member declarations, finishes the type, then, when leaving the outermost class definition, drains deferred queues for default arguments, `noexcept`, NSDMIs, contracts, and member function bodies.
7. Exception-specification parsing prefers `noexcept` first, then dynamic `throw(...)`. In class scope, non-trivial `noexcept(expr)` operands can be cached and reparsed once the complete-class context exists.
8. Error recovery commonly uses `cp_parser_skip_to_end_of_statement`, `cp_parser_skip_to_end_of_block_or_statement`, `cp_parser_skip_to_closing_parenthesis`, and token mutation/insertion heuristics for missing semicolons after class definitions or member declarations.

Notable branch-heavy flows:

- `cp_parser_asm_definition` distinguishes basic asm from GNU extended asm based on colon or `::`, then separately parses outputs, inputs, clobbers, and asm-goto labels.
- `cp_parser_parameter_declaration` creates parameter decls early when default arguments are present so names like `sizeof(i)` in `void f(int i = sizeof(i))` can resolve.
- `cp_parser_member_declaration` first handles special member declarations (`template`, `using`, `@defs`, `static_assert`, consteval block, access declarations) before falling through to decl-specifiers and member-declarator lists.
- `cp_parser_class_head` delays irreversible `xref_tag` work until it confirms that `{` or `:` follows, because a failed tentative class-head parse must not create declarations.

## State And Invariants

Parser state mutated or relied on in this chunk includes:

- `parser->lexer` token position, tentative parse stacks, saved token caches, and token mutation for recovery.
- Scope fields `parser->scope`, `parser->qualifying_scope`, `parser->object_scope`, and pushed scopes from `push_scope`, `pushclass`, `push_inner_scope`, and function-parameter scopes.
- Declaration-context booleans such as `parser->in_function_body`, `in_statement`, `in_switch_statement_p`, `in_unbraced_linkage_specification_p`, `in_unbraced_export_declaration_p`, `in_declarator_p`, `in_type_id_in_expr_p`, `default_arg_ok_p`, and `greater_than_is_operator_p`.
- Template state: `parser->num_template_parameter_lists`, `processing_template_decl`, implicit template scope/parms, `fully_implicit_function_template_p`, `current_template_parms`, and specialization state.
- Class deferred queues: `unparsed_funs_with_default_args`, `unparsed_noexcepts`, `unparsed_nsdmis`, `unparsed_contracts`, and `unparsed_funs_with_definitions`.
- Current class/function globals: `current_class_type`, `current_class_ptr`, `current_class_ref`, `current_function_decl`, `current_access_specifier`, and `scope_chain`.
- OpenMP/OpenACC state: `parser->omp_declare_simd`, `parser->oacc_routine`, `scope_chain->omp_declare_variant_attribute`, `parser->omp_begin_declare_variant_map`, and associated finalization hooks.
- Diagnostic and language-mode globals such as `cxx_dialect`, `pedantic`, `flag_openmp`, `flag_openmp_simd`, `flag_tm`, `flag_contracts`, `flag_concepts`, `modules_p`, and warning options.

Important invariants:

- Side-effectful semantic actions are delayed until tentative parsing is committed. This is explicit in `cp_parser_init_declarator`, `cp_parser_direct_declarator`, parameter parsing, and class-head parsing.
- Parser state saved around nested contexts must be restored on all exits. Examples include class-specifier state, default-argument restrictions, `current_class_ptr/ref`, `in_unbraced_linkage_specification_p`, and transaction/default argument parsing flags.
- Member function bodies, default arguments, `noexcept`, contracts, and NSDMIs are not fully parsed until the complete class context is available.
- The `cp_declarator` tree is the handoff contract between syntactic parsing and semantic creation via `grokdeclarator`, `grokfield`, `start_decl`, and function-definition helpers.
- Attributes are split by placement: decl-specifier attributes, standard attributes, GNU attributes, prefix attributes, bit-field attributes, base-specifier annotations, and late function attributes have different semantic destinations.
- `this` is deliberately injected or forbidden depending on context: trailing return types, NSDMIs, member `noexcept`, static member functions, default arguments, and explicit object parameters all have distinct rules.

## Dependencies

This chunk depends heavily on parser infrastructure and semantic layers elsewhere in GCC:

- Lexer/token APIs: `cp_lexer_peek_token`, `cp_lexer_peek_nth_token`, `cp_lexer_consume_token`, `cp_lexer_save_tokens`, `cp_lexer_rollback_tokens`, `cp_lexer_purge_token`, `cp_lexer_set_token_position`, `cp_token_cache_new`, and `cp_parser_push_lexer_for_tokens`.
- Parser combinators and recovery helpers: `cp_parser_require`, `cp_parser_require_keyword`, tentative parse helpers, `matching_parens`, `matching_braces`, and skip helpers.
- Name/type lookup APIs: `cp_parser_lookup_name`, `cp_parser_lookup_name_simple`, `lookup_qualified_name`, `resolve_typename_type`, `make_typename_type`, `cp_parser_nested_name_specifier(_opt)`, `cp_parser_class_name`, and `cp_parser_template_id`.
- Declaration semantics: `grokdeclarator`, `grokfield`, `grokbitfield`, `start_decl`, `cp_finish_decl`, `finish_member_declaration`, `check_module_decl_linkage`, `xref_tag`, `finish_struct`, `xref_basetypes`, and `finish_base_specifier`.
- Attribute and OpenMP/OpenACC handling: `cp_parser_attributes_opt`, `cp_parser_std_attribute_spec_seq`, `cplus_decl_attributes`, `cp_parser_handle_directive_omp_attributes`, `cp_finalize_omp_declare_simd`, `cp_finalize_oacc_routine`, and OpenMP declare-variant helpers.
- Template machinery: `cp_parser_check_template_parameters`, `push_template_decl`, `maybe_process_partial_specialization`, `finish_fully_implicit_template`, `abort_fully_implicit_template`, and template parameter access checks.
- Expression and initializer parsing from other chunks: constant expressions, assignment expressions, parenthesized expression lists, braced lists, fold/build helpers, and pack expansion helpers.
- Class/function body support: `begin_class_definition`, `cp_parser_save_member_function_body`, `cp_parser_late_parsing_for_member`, `begin_function_body`, `finish_function_body`, `cp_parser_compound_statement`, and constructor-initializer parsing.
- Exception and statement semantics: `build_noexcept_spec`, `add_exception_specifier`, `begin_try_block`, `finish_try_block`, handler setup/finalization, and `build_throw`.
- GCC tree infrastructure: tree codes, `TREE_*` macros, `DECL_*` macros, `TYPE_*` macros, `CONSTRUCTOR_*`, `BINFO_*`, `vec_safe_*`, and diagnostic location/rich-location APIs.

## Risks And Edge Cases

- Tentative parsing is fragile. Moving semantic side effects before `cp_parser_commit_to_tentative_parse` can leave stale declarations, scopes, template parameters, or cached template-id tokens after rollback.
- Declarator parsing has many grammar ambiguities: most vexing parse, abstract vs named declarators, function parameters vs parenthesized initializers, CTAD expressions vs parameter declarations, and type-id parsing inside expressions.
- `cp_parser_init_declarator` is a convergence point for ordinary declarations, range-for declarations, function definitions, defaulted/deleted functions, implicit templates, OpenMP declare-variant, and `auto` deduction. Small changes can affect several unrelated language features.
- Class parsing is delayed and multi-phase. Reordering deferred default arguments, `noexcept`, NSDMIs, contracts, and member function bodies can change name lookup and complete-class-context behavior.
- Member declarations intentionally distinguish static data member initialization, NSDMI token caching, pure specifiers, function definitions, friend declarations, anonymous aggregates, bit-fields, and deduction guides. Their syntax overlaps heavily.
- Exception specifications are version-sensitive: dynamic `throw(...)` is rejected in C++17, `throw()` maps to `noexcept(true)`, and delayed `noexcept` must preserve instantiation data.
- Attribute placement is semantically significant. Incorrectly merging prefix, GNU, standard, bit-field, base-specifier, or OpenMP attributes can produce wrong diagnostics or attach attributes to the wrong declaration.
- Pack expansion handling appears in using-declarations, parameter declarations, initializer lists, base clauses, and exception type lists. Bare parameter pack checks are essential to avoid accepting invalid template code.
- Explicit object parameters have local restrictions in this chunk: they are disallowed in template parameter declarations and requires-expression parameters, cannot be packs, and cannot have default arguments.
- Error recovery sometimes mutates lexer tokens to synthesize semicolons. That improves diagnostics but makes token-position assumptions risky for later code.
- Module and OpenMP declare-variant interactions add non-local effects: variant functions may be hidden by changing linkage, and module interface mode changes mangling/linkage behavior.
- C++ dialect gates are numerous: C++11 attributes/initializer lists/defaulted-deleted/ref qualifiers, C++17 deduction guides/using-declaration lists/template-template `typename`, C++20 `using enum`/designated initializers/constexpr asm and try blocks, and C++26 delete reasons, pack indexes, splices, and variadic friends.

## Unresolved Cross-Chunk References

- The line range begins inside `cp_parser_using_declaration`; the initial setup for `access_declaration_p`, `typename_p`, tentative parse state, diagnostics, and labels before line 24622 is in the previous chunk.
- The line range ends immediately after `cp_parser_yield_expression` starts. Its full parsing of `co_yield` is in the next chunk.
- Many called parser routines are outside this range, including expression parsing, decl-specifier parsing, template parsing, namespace-name parsing, ctor-initializer parsing, compound statements, requires clauses, contract parsing, Objective-C++ helpers, and splice parsing.
- Semantic functions such as `finish_using_decl`, `finish_using_directive`, `grokdeclarator`, `grokfield`, `start_decl`, `cp_finish_decl`, `finish_struct`, `xref_tag`, `xref_basetypes`, `finish_base_specifier`, and exception/try finalizers are implemented outside this chunk.
- Data structure definitions for `cp_parser`, `cp_declarator`, `cp_decl_specifier_seq`, `cp_parameter_declarator`, `cp_token`, `omp_begin_declare_variant_map_entry`, and tree macros are outside this chunk.
- Deferred queues are populated here but also consumed or populated elsewhere. Whole-file research must reconcile all producers and consumers of `unparsed_funs_with_default_args`, `unparsed_noexcepts`, `unparsed_nsdmis`, `unparsed_contracts`, and `unparsed_funs_with_definitions`.
- OpenMP declare-variant state is partially handled here, but directive parsing and attribute construction live elsewhere.
- The class/member parsing flow here depends on earlier grammar dispatch deciding when to call `cp_parser_class_specifier` and later chunks handling following statement/expression forms.


### chunk_d493b73f7c91_0005 lines 32634-41041

# Chunk Research: chunk_d493b73f7c91_0005

Source path: `sources/gcc/gcc/cp/parser.cc`
Line range: 32634-41041

## Scope

This chunk covers a large middle/tail section of the GCC C++ parser. It starts with the end of coroutine `co_yield` parsing from the previous chunk, then implements GNU asm helpers, GNU and standard C++ attribute parsing, C++26 annotations, contracts, concepts/requires expressions, name lookup support, template and constructor-declarator helpers, function-definition and delayed member parsing, declaration-specifier diagnostics, tentative parsing machinery, and most Objective-C++ expression/declaration/statement parsing through the beginning of `@property` handling.

The code is almost entirely parser implementation: static parser routines consume `cp_token` streams from `parser->lexer`, build GCC `tree` or `cp_expr` nodes, maintain parser/global semantic state, and call into semantic subsystems for declarations, constraints, contracts, Objective-C, OpenMP, modules, diagnostics, and delayed parsing.

## APIs And Entry Points

Visible parser APIs and helpers include:

- GNU asm helpers: `cp_parser_asm_specification_opt`, `cp_parser_asm_operand_list`, `cp_parser_asm_clobber_list`, and `cp_parser_asm_label_list`.
- Attribute lookahead and parsing: `cp_next_tokens_can_be_*_attribute_p`, `cp_nth_tokens_can_be_*_attribute_p`, `cp_parser_attributes_opt`, `cp_parser_gnu_attributes_opt`, `cp_parser_gnu_attribute_list`, `cp_parser_std_attribute`, `cp_parser_std_attribute_list`, `cp_parser_std_attribute_spec`, `cp_parser_std_attribute_spec_seq`, and skip helpers for balanced/attribute token sequences.
- OpenMP attribute argument support: `cp_parser_omp_directive_args` and `cp_parser_omp_sequence_args`, which preserve deferred directive token ranges in `DEFERRED_PARSE` nodes.
- C++26 annotation support: `cp_parser_annotation` and `cp_parser_annotation_list`.
- Contract parsing: `cp_parser_contract_assert`, `cp_function_contract_specifier_intro`, `cp_maybe_function_contract_specifier`, `cp_parser_function_contract_specifier`, `cp_parser_function_contract_specifier_seq`, plus exported late parsers `cp_parser_late_contract_condition` and `cp_parser_late_contracts`.
- Concepts and requires support: `cp_parser_concept_definition`, requires-clause parsing, requires-expression parsing, requirement parameter/body/sequence parsing, and simple/type/compound/nested requirement parsers.
- Lookup/template support: `cp_parser_lookup_name`, `cp_parser_lookup_name_simple`, `cp_parser_maybe_treat_template_as_class`, template-parameter-list validation, `cp_parser_global_scope_opt`, `cp_parser_constructor_declarator_p`, function-definition parsers, template-declaration parsers, functional casts, template argument list parsing, and delayed parsing helpers for member bodies/default arguments/NSDMI.
- Diagnostics and parser utility routines: declaration-specifier state setters, required-token diagnostics, template-parameter-list recovery, token-kind predicates, class-key/redundant-tag/mismatched-tag diagnostics, pre-parsed nested-name-specifier consumption, default-argument token caching, and tentative parse commit/rollback.
- Objective-C++ parser entry points: `cp_parser_objc_expression`, message/selector/type/method parsers, ObjC declarations (`@class`, `@protocol`, `@interface`, `@implementation`, `@end`), ObjC statements (`@try`, `@synchronized`, `@throw`), ivar/property helpers, and prefix-attribute validation.

Most functions are `static` and internal to `parser.cc`. Non-static visible functions in this range include `cp_parser_late_contract_condition`, `cp_parser_late_contracts`, `decl_spec_seq_has_spec_p`, `defparse_location`, and the `class_decl_loc_t` diagnostic methods.

## Control Flow

Attribute parsing is layered as lookahead, optional sequence parsing, and concrete GNU/std parsing. `cp_parser_attributes_opt` loops over adjacent GNU `__attribute__` and standard `[[...]]` or `alignas` forms, chaining results with `attr_chainon`. GNU attributes parse identifier/keyword names and optional parenthesized expression lists. Standard attributes parse optional `using ns:`, scoped tokens, special GNU-equivalent attributes, empty-list diagnostics, pack expansions, OpenMP deferred attributes, unknown-attribute skipped balanced tokens, and `alignas` type-vs-expression ambiguity through tentative parsing.

Contracts follow a split immediate/deferred path. Contract assertions parse a condition directly in a contract scope. Function pre/post specifiers parse contextual names `pre`/`post`, ignored attributes, optional postcondition result identifiers, and the condition. When inside a class definition, the condition tokens are cached in a `DEFERRED_PARSE` node and later reparsed by `cp_parser_late_contract_condition`; otherwise the condition is parsed immediately with `current_class_ref` temporarily constified and `processing_postcondition` set as needed.

Requires-clause parsing detects `requires` availability, diagnoses likely missing double `requires` before a requires-expression, and parses constraint logical-or expressions under `processing_constraint_expression_sentinel` and incremented `processing_template_decl`. Requires-expressions enter a local function-parameter scope, mark local parameters as constraint variables, parse a requirement body, and optionally instantiate/check the expression immediately outside templates. Requirement parsing dispatches by leading token to compound, type, nested, or simple requirements and uses tentative parsing to disambiguate `typename` type requirements from simple expressions.

Lookup and template helpers are control hubs for later parser chunks. `cp_parser_lookup_name` clears `parser->context->object_type`, handles already-resolved template IDs, destructor lookup, dependent-scope deferral, qualified lookup, constructor-name special cases, namespace/template/type filters, ambiguity reporting, and result wrapping in `cp_expr`. Constructor-declarator detection is entirely tentative: it checks nested-name-specifiers, deduction guides, class-name matches, parameter-list starts, GNU/std attributes in parameter contexts, and then rolls back all consumed tokens.

Function parsing transitions from declarations to semantic function state. `cp_parser_function_definition_from_specifiers_and_declarator` calls `start_function`, performs deferred access checks, finalizes OpenMP/OpenACC routine state, skips duplicate/failed definitions, or delegates to `cp_parser_function_definition_after_declarator`. The latter sets `parser->in_function_body`, clears surrounding template-parameter-list applicability, handles function transaction/try blocks or normal function body parsing, calls `finish_function`, module linkage checks, `expand_or_defer_fn`, and restores parser state.

Delayed parsing caches token ranges for in-class member bodies, default arguments, NSDMI, OpenMP directive attributes, and contracts. Later parsers push saved token caches onto the lexer stack, enter relevant template/function/default-argument scopes, parse as if from the original stream, update previously created instantiations, and pop back to the main lexer.

Tentative parsing is implemented by stacking `cp_parser_context` objects and lexer token-save frames. Starting a tentative parse saves tokens and defers access checks. Successful definite parsing commits tokens and merges deferred checks upward; failure rolls back tokens and discards deferred checks. Separate commit helpers can commit all nested tentative contexts or only the topmost context.

Objective-C++ control flow dispatches on `@` keywords and ObjC punctuation. Message expressions parse receiver and selector arguments inside `[...]`, with receiver disambiguation between expression and type via tentative parsing. ObjC declaration parsing dispatches `@class`, `@protocol`, `@interface`, `@implementation`, and `@end`; interfaces and implementations parse superclass/category/protocol refs, ivars, and method prototype/definition lists. ObjC statements dispatch `@try`, `@synchronized`, and `@throw` to corresponding builders.

## State And Data Structures

The dominant mutable state is `cp_parser` plus GCC front-end globals:

- Lexer state: almost every function peeks, consumes, saves, rolls back, commits, or pushes/pops token streams through `parser->lexer`.
- Parser scope fields: `parser->scope`, `parser->qualifying_scope`, `parser->object_scope`, and `parser->context->object_type` are set and cleared by name lookup, global-scope parsing, pre-parsed nested-name-specifier handling, template argument parsing, and type requirement parsing.
- Parser mode flags: `in_function_body`, `in_unbraced_linkage_specification_p`, `num_template_parameter_lists`, `greater_than_is_operator_p`, `fully_implicit_function_template_p`, `implicit_template_parms`, `implicit_template_scope`, `auto_is_implicit_function_template_parm_p`, `translate_strings_p`, `objective_c_message_context_p`, `local_variables_forbidden_p`, and `in_result_type_constraint_p` are temporarily overridden and restored.
- Semantic globals: `processing_template_decl`, `processing_postcondition`, `processing_constraint_expression`, `cp_unevaluated_operand`, `c_inhibit_evaluation_warnings`, `current_class_ref`, `current_class_ptr`, `contract_class_ptr`, `current_function_decl`, `current_class_type`, `current_access_specifier`, `current_lang_name`, and namespace/module state are read or mutated.
- Deferred queues: `unparsed_funs_with_definitions`, `unparsed_funs_with_default_args`, `unparsed_noexcepts`, and `unparsed_contracts` collect work for later parsing.
- Tree state: attributes are represented as `TREE_LIST` chains; deferred parses use `DEFERRED_PARSE` with `DEFPARSE_TOKENS` and `DEFPARSE_INSTANTIATIONS`; default arguments live in `TREE_PURPOSE` of function parameter type lists; contracts are attached and later updated on function declarations.
- `class_decl_loc_t` owns a static `hash_map<tree_decl_hash, class_decl_loc_t> class2loc` mapping class `TYPE_DECL`s to recorded class-key locations for `-Wmismatched-tags` and `-Wredundant-tags`.
- Objective-C state is delegated through calls such as `objc_start_class_interface`, `objc_add_method_declaration`, `objc_start_method_definition`, `objc_add_instance_variable`, and property attribute structures stored in an `auto_delete_vec<property_attribute_info>`.

State restoration is a major correctness requirement. The chunk uses RAII sentinels such as `make_temp_override`, `auto_suppress_location_wrappers`, `cp_unevaluated`, `cp_evaluated`, `tentative_firewall`, `scope_sentinel`, `auto_timevar`, and `temp_override`, but also performs many manual save/restore operations.

## Dependencies

This code depends on parser/lexer infrastructure defined earlier in `parser.cc` or headers: `cp_parser`, `cp_lexer_*`, `cp_token`, matching delimiter helpers, `cp_parser_context`, token caches, parser flags, required-token enums, and many grammar functions outside this chunk (`cp_parser_expression`, `cp_parser_primary_expression`, `cp_parser_type_id`, `cp_parser_decl_specifier_seq`, `cp_parser_declarator`, statement parsers, class parsers, pragma parsers, and more).

Semantic dependencies include GCC tree APIs and C++ front-end routines: declaration builders (`start_function`, `finish_function`, `grokmethod`, `grokfield`, `grokbitfield`, `grokdeclarator`), lookup (`lookup_qualified_name`, `lookup_name`, `lookup_destructor`), templates (`finish_template_decl`, `maybe_begin_member_template_processing`, `most_general_template`), constraints (`finish_requires_expr`, `finish_*_requirement`, `combine_constraint_expressions`), contracts (`grok_contract`, `update_late_contract`, `rebuild_postconditions`), attributes (`lookup_attribute_spec`, `canonicalize_attr_name`, `attribute_ignored_p`), diagnostics, modules, OpenMP/OpenACC, Objective-C runtime/front-end builders, and transaction-memory hooks.

Dialect and option globals gate behavior: `cxx_dialect`, `flag_concepts`, `flag_contracts`, `flag_openmp`, `flag_openmp_simd`, `pedantic`, `warn_long_long`, `warn_mismatched_tags`, `warn_redundant_tags`, `modules_p`, and Objective-C keyword state.

## Risks And Edge Cases

The biggest risk class is parser state leakage. Many functions temporarily mutate scope, template-depth applicability, token interpretation, unevaluated/evaluated state, current class object constness, and access-check deferral. Any early return added to these paths must preserve the existing RAII or manual restoration discipline.

Tentative parsing is fragile because diagnostics and side effects must be suppressed or rollback-safe until committed. Helpers such as `cp_parser_constructor_declarator_p`, ObjC receiver disambiguation, `alignas` type/expression parsing, and default-argument comma disambiguation rely on correct `cp_parser_parse_tentatively`, `cp_parser_parse_definitely`, and abort behavior.

Deferred token caches are sensitive to token boundaries. Member bodies, default arguments, NSDMI, contracts, and OpenMP directive attributes store `[first,last]` token ranges and are later reparsed with different scopes active. Off-by-one changes or consuming a delimiter too early can corrupt later parsing or make diagnostics point at stale locations.

Attribute parsing mixes standard, GNU, OpenMP, C++26 annotation, and unknown-attribute behavior. Unknown standard attributes deliberately skip balanced tokens and mark `TREE_VALUE` as `error_mark_node`, while OpenMP attributes preserve raw tokens for later parsing. Treating those cases uniformly would lose information or misdiagnose.

Constraint parsing has several diagnostic recovery paths for unparenthesized primary constraints, lambda requires-clauses, omitted `requires` in requires-expressions, and concept-id tests in simple requirements. These paths intentionally accept malformed input after warning/error to improve recovery.

`class_decl_loc_t` persists warning state across the translation unit and deliberately mutates `current_function_decl` while issuing diagnostics. Its copy semantics are hand-written because `vec` is not trivially safe to copy; changes to its storage or hash-map usage can create lifetime or duplicate-warning issues.

Objective-C++ parsing shares behavior with C Objective-C parsers in several comments and has compatibility allowances such as optional semicolons, interstitial C++ declarations, method prefix-attribute warnings, optional/required protocol markers, and operator tokens as selector names. Changes here may need synchronization with C parser counterparts.

Error recovery often skips to end of statement/block/parenthesis and then continues. Adding semantic work after a possible `error_mark_node` without checking can create cascaded diagnostics or crashes.

## Unresolved Cross-Chunk References

The chunk begins in the tail of coroutine `co_yield` parsing; the function header and earlier operand parsing context are in the previous chunk.

Many called grammar functions are defined outside this range, including expression, declaration, class, namespace, pragma, statement, template-parameter, type-id, lambda, transaction, function-try-block, ctor-initializer, and Objective-C synthesize/dynamic parsers. The merged per-file report must connect those call sites to the surrounding parser grammar.

Several data types and enums used here are defined outside the chunk: `cp_parser`, `cp_token`, `cp_expr`, `cp_declarator`, `cp_decl_specifier_seq`, `cp_parameter_declarator`, `required_token`, `tag_types`, `LOOK_want`, `property_attribute_info`, `attribute_spec`, and tree-code/access-check structures.

Semantic builders and validators are mostly external to this range. In particular, contract semantics, constraint normalization/substitution, name lookup, declaration creation, module linkage, OpenMP/OpenACC finalization, Objective-C runtime tree construction, and transaction-memory parsing need cross-chunk or cross-file research to explain final behavior.

The final function in this chunk, `cp_parser_objc_at_property_declaration`, is incomplete at line 41041; the rest of property attribute parsing, declaration emission, and semicolon recovery continues in the next chunk.


### chunk_dcdda64dbc8d_0006 lines 41042-50000

# Chunk Research: chunk_dcdda64dbc8d_0006

Source path: `sources/gcc/gcc/cp/parser.cc`
Line range: 41042-50000

## Scope

This chunk starts inside the tail of Objective-C++ `@property` parsing, then covers Objective-C++ `@synthesize` and `@dynamic` declarations. The bulk of the chunk is the C++ parser's OpenMP/OpenACC clause and directive parsing layer: clause-name recognition, variable-list parsing, individual clause parsers, OpenACC/OpenMP clause dispatchers, structured block helpers, several standalone OpenMP directive parsers, and the front half of OpenMP loop-nest parsing. The range ends at the start of `insert_structured_blocks`, so loop-body reassembly continues in the next chunk.

## APIs and Entry Points

- `cp_parser_objc_at_synthesize_declaration` and `cp_parser_objc_at_dynamic_declaration` parse Objective-C++ property implementation directives and call `objc_add_synthesize_declaration` / `objc_add_dynamic_declaration`.
- `cp_parser_omp_clause_name` is the central lexical classifier for OpenMP/OpenACC clauses. It maps keywords and identifier strings to `pragma_omp_clause` values and consumes the clause-name token only on success.
- `check_no_duplicate_clause` is a shared validator over already-built clause chains using `omp_find_clause`.
- `cp_parser_omp_var_list_no_open` and `cp_parser_omp_var_list` are foundational variable-list parsers for OpenMP/OpenACC clauses. They build either real `OMP_CLAUSE_*` nodes or `TREE_LIST` entries for callers that need custom clause construction.
- OpenACC-specific clause parsers include data clauses, `deviceptr`, simple flag clauses, integer expression clauses, shape clauses (`gang`, `worker`, `vector`), `tile`, `wait`, `async`, and compute-form `self`.
- OpenMP clause parsers include `collapse`, `default`, `final`, `indirect`, `if`, `num_threads`, `num_tasks`, `grainsize`, `priority`, `hint`, `filter`, `defaultmap`, `order`, `bind`, `ordered`, `reduction`, `schedule`, `num_teams`, `thread_limit`, `partial`, `aligned`, `allocate`, `uses_allocators`, `lastprivate`, `linear`, `safelen`, `simdlen`, `doacross`, `detach`, `affinity`, `depend`, `from`/`to`, `dyn_groupprivate`, `map`, `device`, `dist_schedule`, `proc_bind`, `interop`, `device_type`, and `init`.
- `cp_parser_oacc_all_clauses` and `cp_parser_omp_all_clauses` are dispatchers. They loop over pragma tokens, call the appropriate clause parser, validate the directive-specific mask, and optionally call `finish_omp_clauses`.
- Structured-block helpers include `cp_parser_begin_omp_structured_block`, `cp_parser_end_omp_structured_block`, `cp_parser_omp_structured_block`, and `cp_parser_omp_structured_block_sequence`.
- Standalone directive parsers in this chunk include `cp_parser_omp_allocate`, `cp_parser_omp_atomic`, `cp_parser_omp_barrier`, `cp_parser_omp_critical`, `cp_parser_omp_depobj`, and `cp_parser_omp_flush`.
- Loop helpers include `cp_parser_omp_for_cond`, `cp_parser_omp_for_incr`, `cp_parser_omp_for_loop_init`, `cp_convert_omp_range_for`, `cp_finish_omp_range_for`, `cp_parser_omp_section_scan`, `cp_parser_omp_scan_loop_body`, `cp_parser_next_tokens_can_be_canon_loop`, and most of `cp_parser_omp_loop_nest`.

## Control Flow

- Objective-C++ property parsing recovers from malformed property attribute lists by tracking `syntax_error`, consuming commas when useful, and skipping to the closing parenthesis on error. It then parses struct-style property declarations, reverses comma-separated property chains, and registers each declaration.
- Clause-name recognition is string-switch driven. Reserved C++ keywords such as `if`, `default`, `delete`, `private`, and `for` are handled before general `CPP_NAME` identifiers.
- Variable-list parsing is intentionally broad. It handles `this`, function-name builtins, `omp_all_memory`, id-expressions with lookup, component references, array sections, map/to/from lvalue forms, tentative parsing for `depend` and `affinity`, and recovery to commas or closing parentheses.
- OpenACC and OpenMP clause dispatchers repeatedly parse a clause, compare the parsed clause kind against the allowed mask, and roll back to the previous clause chain when a clause is syntactically recognized but invalid for the current directive.
- Many clause parsers share the pattern: require `(`, parse one or more expressions or identifiers, validate duplicated clauses, build an `OMP_CLAUSE_*` node, fill clause-specific fields, link the node to the head of the clause list, and recover by skipping to the closing parenthesis.
- Modifier-heavy parsers use lookahead and tentative parsing. Examples include `allocate`, `uses_allocators`, `linear`, `from`/`to`, `map`, `depend`, `affinity`, and `init`.
- `cp_parser_omp_atomic` first parses pragma-level atomic clauses and memory-order modifiers, normalizes incompatible combinations, then parses several statement grammars for read/write/update/capture/compare forms. It uses tentative expression parsing and tree equality checks to classify valid atomic update and conditional compare forms before calling `finish_omp_atomic`.
- `cp_parser_omp_loop_nest` recursively parses canonical loop nests. It also accepts OpenMP loop transformation directives (`unroll`, `tile`) at nested-loop positions, records per-depth loop data into `parser->omp_for_parse_state`, handles range-for lowering, and stores placeholders for later loop reassembly.

## State and Invariants

- Clause lists are singly-linked `tree` chains through `OMP_CLAUSE_CHAIN`; parsers generally prepend new clauses and later semantic finishing validates and normalizes them.
- Clause parser state is carried in `cp_parser`, especially `parser->lexer`, `parser->scope`, `parser->qualifying_scope`, `parser->object_scope`, `parser->colon_corrects_to_scope_p`, `parser->colon_doesnt_start_class_def_p`, `parser->in_statement`, `parser->omp_attrs_forbidden_p`, and `parser->omp_for_parse_state`.
- `cp_parser_omp_var_list_no_open` temporarily disables colon-to-scope correction when a colon can terminate a list or denote an array section/range. It must restore the parser flag on all exits.
- OpenMP iterator modifiers introduce `sk_omp` scopes, build artificial iterator variables, store range data in `TREE_VEC`s, and later attach the block to iterator metadata.
- `map`, `to`, `from`, `depend`, and `affinity` clauses can attach iterator metadata to clause nodes. `map` can also inject synthetic push/pop mapper-name clauses around the mapped-list segment.
- `cp_parser_omp_modifier_prefer_type` serializes `prefer_type` data into an unsigned-char string tree; during template parsing it also stores unresolved integer expressions in an auxiliary `TREE_VEC`.
- `cp_parser_omp_atomic` uses `code`, `opcode`, `memory_order`, `fail`, `capture`, `compare`, `weak`, `structured_block`, `no_semicolon`, and `extra_scope` as a compact state machine over the atomic grammar.
- OpenMP loop parsing depends on `omp_for_parse_state` vectors for declarations, init/condition/increment expressions, original range-for declarations, block placeholders, body blocks, and pre-body code. Its `depth`, `count`, `want_nested_loop`, `in_intervening_code`, `fail`, `ordered_cl`, `inscan`, and `code` fields control recursion and diagnostics.

## Dependencies

- Lexer and parser infrastructure: `cp_lexer_*`, `cp_parser_*` expression/declaration helpers, `matching_parens`, `matching_braces`, tentative parse APIs, scope APIs, and statement-list APIs.
- GCC tree builders and predicates: `build_omp_clause`, `build_tree_list`, `tree_cons`, `make_tree_vec`, `build_stmt`, `build2`, `fold_non_dependent_expr`, `cp_fully_fold`, `cp_tree_equal`, `identifier_p`, `DECL_*`, `TREE_*`, and `OMP_CLAUSE_*` accessors.
- OpenMP/OpenACC semantic finishers and helpers: `finish_omp_clauses`, `finish_omp_atomic`, `finish_omp_barrier`, `c_finish_omp_critical`, `finish_omp_depobj`, `finish_omp_flush`, `finish_omp_structured_block`, `begin_omp_structured_block`, `grok_omp_array_section`, `build_omp_array_section`, and mapper/array-section handling later in semantics.
- Objective-C front-end hooks: `cp_parser_objc_struct_declaration`, `objc_add_property_declaration`, `objc_add_synthesize_declaration`, and `objc_add_dynamic_declaration`.
- Global OpenMP state and constants: `omp_requires_mask`, `OMP_REQUIRES_*`, `C_ORT_*`, `GOMP_MAP_*`, `GOMP_ASYNC_NOVAL`, `GOMP_INTEROP_IFR_*`, `omp_clause_code_name`, pragma clause enums, and OpenMP/OpenACC tree codes.
- C++ semantic helpers: name lookup, `finish_this_expr`, `process_outer_var_ref`, `outer_automatic_var_p`, `mark_exp_read`, `mark_rvalue_use`, `mark_lvalue_use`, `do_auto_deduction`, range-for lookup/lowering helpers, decomposition handling, and warning/error reporting APIs.

## Risks

- Clause parsing is token-position sensitive. Small lookahead or recovery changes can easily consume one token too many and corrupt parsing of later clauses or statements.
- Many parsers prepend clauses and then mutate only the newly added subchain. Incorrect list boundaries (`c != list`) would leak modifiers into previously parsed clauses.
- `cp_parser_omp_var_list_no_open` handles both ordinary identifiers and arbitrary lvalue locators. Changes to array-section normalization, `REFERENCE_REF_P` stripping, or component-reference continuation can affect later OpenMP semantic analysis.
- Tentative parsing paths for `depend`, `affinity`, `linear`, `allocate`, `uses_allocators`, `map`, and atomic expressions require balanced commit/abort behavior. Missing restoration of parser flags or scopes could cause cascading parse failures.
- OpenMP version compatibility diagnostics are embedded here, including deprecated `depend(source/sink)`, legacy `uses_allocators`, old `linear` modifier forms, `master` proc-bind affinity, `-` reductions, and unseparated map modifiers. Removing or moving these warnings can change user-facing diagnostics and fix-it hints.
- `cp_parser_omp_atomic` accepts many grammar variants and rewrites them into a small set of semantic forms. Its use of tree equality means apparently equivalent source forms can be rejected if their parsed trees differ.
- Loop-nest parsing mutates `parser->omp_for_parse_state` recursively and uses placeholder statements for later reassembly. Errors in depth/count accounting or placeholder ordering can miscompile collapsed loops, transformed loops, intervening code, or range-for loops.
- Range-for handling temporarily rewrites internal declaration names and decomposition value expressions, especially during template instantiation. This is fragile around scopes, lifetime extension, and nested range-for loops.
- Several clauses intentionally defer detailed validation to `finish_omp_clauses` or later semantic passes; this chunk may accept syntactically valid but semantically invalid trees.

## Unresolved Cross-Chunk References

- The chunk begins inside the previous Objective-C++ `@property` parser; the function header and earlier property-attribute handling are outside this range.
- `insert_structured_blocks` starts at line 49995 but its implementation continues after line 50000, so structured block insertion and the remaining OpenMP loop reassembly logic require the next chunk.
- `cp_parser_omp_unroll` and `cp_parser_omp_tile` are forward-declared in this chunk but defined elsewhere.
- The full construction and finalization of OpenMP loop constructs are only partially visible. Later code must consume the `omp_for_parse_state` vectors and placeholders populated by `cp_parser_omp_loop_nest`.
- Semantic meaning of the generated clause trees depends on `finish_omp_clauses`, `finish_omp_atomic`, `finish_omp_for`, mapper handling, array-section lowering, and OpenMP/OpenACC semantic checks outside this chunk.
- The exact directive masks passed to `cp_parser_oacc_all_clauses` and `cp_parser_omp_all_clauses` are defined by directive parsers outside this range.


### chunk_84ac5e441683_0007 lines 50001-57877

# Chunk Research: chunk_84ac5e441683_0007

Source path: `sources/gcc/gcc/cp/parser.cc`  
Line range: 50001-57877

## Scope

This chunk is the final 7,877-line tail of the C++ parser implementation. It begins inside the worker for OpenMP loop-nest structured-block marking, then contains complete parser/finalizer entry points for:

- OpenMP/OpenACC loop constructs, combined constructs, target/data constructs, declaration pragmas, metadirectives, assumptions, `dispatch`, `requires`, `error`, and `interop`.
- OpenACC `routine` deferred handling.
- Transactional memory statements, expressions, function transaction blocks, and cancellation.
- General pragma dispatch for C++ parsing.
- The external `c_parse_file` parser entry point.
- Abbreviated/fully implicit function template parameter synthesis.
- The `extern "C"` diagnostic helper and generated GTY include.

The chunk is not a standalone subsystem: most expression, declaration, clause, and statement parsers are defined earlier in `parser.cc`, and most semantic finishers are in C/C++ frontend OpenMP, OpenACC, transaction, template, and declaration code outside this chunk.

## APIs And Entry Points

Visible helper APIs for OpenMP loop body surgery:

- `find_structured_blocks(tree *tp, tree inner)` recursively searches `BIND_EXPR`, `STATEMENT_LIST`, `TRY_FINALLY_EXPR`, and `CLEANUP_STMT` bodies for a placeholder. When the placeholder is found inside a statement list that contains extra statements, it calls the previous-chunk `insert_structured_blocks` helper to wrap intervening code in `OMP_STRUCTURED_BLOCK` markers.
- `substitute_in_tree(tree *context, tree orig, tree repl, bool flatten)` and `substitute_in_tree_walker` replace placeholder trees with built statement/block subtrees. They optionally merge nested `BIND_EXPR`s and remove redundant empty `BIND_EXPR`s outside template parsing.
- `fixup_blocks_walker` rebuilds `BLOCK_SUPERCONTEXT`, `BLOCK_CHAIN`, and `BLOCK_SUBBLOCKS` links after loop-body tree rewrites.
- `cp_parser_omp_for_loop(cp_parser *, enum tree_code code, tree clauses, tree *cclauses, bool *if_p)` parses and builds canonical OpenMP/OpenACC loop nests for `OMP_FOR`, `OMP_SIMD`, `OMP_LOOP`, `OMP_DISTRIBUTE`, `OMP_TASKLOOP`, `OACC_LOOP`, `OMP_TILE`, and `OMP_UNROLL`.

OpenMP executable construct parsers include:

- Loop and combined-loop forms: `cp_parser_omp_loop`, `cp_parser_omp_simd`, `cp_parser_omp_for`, `cp_parser_omp_distribute`, `cp_parser_omp_taskloop`, `cp_parser_omp_tile`, and `cp_parser_omp_unroll`.
- Structured-block forms: `cp_parser_omp_parallel`, `cp_parser_omp_master`, `cp_parser_omp_masked`, `cp_parser_omp_sections`, `cp_parser_omp_single`, `cp_parser_omp_scope`, `cp_parser_omp_task`, `cp_parser_omp_taskgroup`, and `cp_parser_omp_teams`.
- Standalone/utility forms: `cp_parser_omp_taskwait`, `cp_parser_omp_taskyield`, `cp_parser_omp_groupprivate`, `cp_parser_omp_threadprivate`, `cp_parser_omp_cancel`, `cp_parser_omp_cancellation_point`, `cp_parser_omp_interop`, `cp_parser_omp_nothing`, and `cp_parser_omp_error`.
- Target/data forms: `cp_parser_omp_target`, `cp_parser_omp_target_data`, `cp_parser_omp_target_enter_data`, `cp_parser_omp_target_exit_data`, and `cp_parser_omp_target_update`.
- Dispatch: `cp_parser_omp_dispatch_body` and `cp_parser_omp_dispatch`.

OpenMP declarative/meta APIs include:

- `cp_parser_omp_declare_simd`, `cp_parser_late_parsing_omp_declare_simd`, `cp_finish_omp_declare_variant`, and `cp_parser_omp_declare` for deferred `declare simd`/`declare variant`, including equivalent attribute syntax replay.
- `cp_maybe_parse_omp_decl(tree decl, tree d)` for parsing `omp::decl` deferred tokens attached to declarations.
- `handle_omp_declare_target_clause`, `cp_parser_omp_declare_target`, `cp_parser_omp_begin`, and `cp_parser_omp_end` for explicit and scoped declare-target/declare-variant/assumes state.
- `cp_parser_omp_context_selector`, `cp_parser_omp_context_selector_specification`, and `cp_parser_omp_assumption_clauses` for context selectors and assumption clauses.
- `analyze_metadirective_body` and `cp_parser_omp_metadirective` for metadirective candidate collection, lexer replay, and variant construction.
- `cp_parser_omp_declare_reduction_exprs`, `cp_parser_omp_declare_reduction`, and `cp_parser_omp_declare_mapper` for user-defined reductions and mappers.
- `cp_parser_omp_requires` for translation-unit-level `requires`.

OpenACC APIs include:

- Runtime constructs: `cp_parser_oacc_cache`, `cp_parser_oacc_data`, `cp_parser_oacc_host_data`, `cp_parser_oacc_enter_exit_data`, `cp_parser_oacc_loop`, `cp_parser_oacc_compute`, `cp_parser_oacc_update`, and `cp_parser_oacc_wait`.
- Declarative constructs: `cp_parser_oacc_declare`, `cp_parser_oacc_routine`, `cp_parser_late_parsing_oacc_routine`, and `cp_finalize_oacc_routine`.

Pragma and parser frontend APIs include:

- `cp_parser_omp_construct` routes OpenMP/OpenACC statement pragmas to the construct-specific parser after context-independent checks.
- `cp_parser_pragma(cp_parser *, enum pragma_context, bool *if_p)` is the normal pragma dispatcher for C++ parsing. It consumes the `CPP_PRAGMA` token, validates context, handles OpenMP/OpenACC/GCC pragmas, and invokes generic C pragma handlers for external pragmas.
- `pragma_lex` and `pragma_lex_discard_to_eol` expose tokens to pragma handlers. In preprocess-only mode, `maybe_read_tokens_for_pragma_lex` fills the parser lexer buffer on demand.
- `cp_parser_initial_pragma` special-cases `#pragma GCC pch_preprocess` before normal lexer construction.
- `c_parse_file` is the translation-unit parse entry point used by the C++ frontend.

Transactional memory APIs include `cp_parser_txn_attribute_opt`, `cp_parser_transaction`, `cp_parser_transaction_expression`, `cp_parser_function_transaction`, and `cp_parser_transaction_cancel`.

Implicit template helpers include `make_generic_type_name`, `maybe_start_implicit_template`, `synthesize_implicit_template_parm`, `finish_fully_implicit_template`, and `abort_fully_implicit_template`.

## Control Flow

OpenMP loop parsing is centered on `cp_parser_omp_for_loop`. It first derives the expected loop count from `collapse`, OpenACC `tile`, OpenMP `sizes`, or `ordered(n)` clauses, validates `ordered >= collapse`, and rejects non-canonical starts with `cp_parser_next_tokens_can_be_canon_loop`. It initializes an `omp_for_parse_data` object on the stack, installs it as `parser->omp_for_parse_state`, and calls `cp_parser_omp_loop_nest` from the previous chunk to recursively parse loop levels.

After loop-nest parsing, `cp_parser_omp_for_loop` rewrites the temporary parse shape. The parser initially builds nested init/body blocks in source order. The chunk then:

- Inserts `OMP_STRUCTURED_BLOCK` markers around intervening code by searching body blocks for later init placeholders.
- Substitutes inner body blocks into outer body placeholders, and inner init blocks into outer init placeholders.
- Calls `finish_omp_for` to construct the actual `OMP_FOR`-family node.
- Checks binding-expression references in intervening code with `c_omp_check_loop_binding_exprs`.
- Splices the `OMP_FOR` node into the init-block tree, calls `finish_omp_for_block` for non-OpenACC loops, repairs `BLOCK` links when not processing templates, and finally adds either the rewritten init block or the standalone result statement.

Combined OpenMP constructs follow a repeated pattern. The outer parser appends a directive word to `p_name`, extends an allowed clause mask, peeks for a following construct keyword, optionally allocates a local `tree cclauses[C_OMP_CLAUSE_SPLIT_COUNT]`, parses nested clauses, and surrounds nested parsing with `begin_omp_structured_block`/`finish_omp_structured_block` and `cp_parser_begin_omp_structured_block`/`cp_parser_end_omp_structured_block`. Split clauses are produced by `cp_omp_split_clauses`, which delegates to `c_omp_split_clauses` and then `finish_omp_clauses` for each split set.

Target constructs branch early on subkeywords. `target teams`, `target parallel`, and `target simd` recurse into their nested construct parsers and then build/finalize an enclosing target node. Plain `target` parses all target clauses, synthesizes `map(always,tofrom)` clauses for `in_reduction`, instantiates mappers outside template parsing, calls `finish_omp_clauses`, adjusts map clauses, parses a structured block, and calls `finish_omp_target`. `target data`, `target enter data`, `target exit data`, and `target update` perform directive-specific clause validation before building standalone or structured-block target nodes.

OpenACC compute flow mirrors OpenMP combined constructs but uses OpenACC clause masks and finishers. `kernels`, `parallel`, and `serial` can combine with `loop`; in that case `cp_parser_oacc_loop` splits loop and compute clauses via `c_oacc_split_loop_clauses` and parses the loop through `cp_parser_omp_for_loop` with code `OACC_LOOP`.

Metadirective parsing is token-replay based. `cp_parser_omp_metadirective` parses `when`, `otherwise`, and deprecated `default` clauses, categorizes each candidate directive, stores synthetic pragma tokens plus clause tokens, optionally records the shared body tokens with `analyze_metadirective_body`, then reparses each candidate in a temporary lexer. Each parse creates an `OMP_METADIRECTIVE` variant. Outside template parsing it tries `omp_early_resolve_metadirective` and expands a resolved candidate immediately.

`declare simd` and `declare variant` also use deferred token replay. `cp_parser_omp_declare_simd` stores pragma token caches until the next declaration is parsed. `cp_parser_late_parsing_omp_declare_simd` replays those caches after function declarator parsing, turning clauses into declaration attributes. The same late function can convert `omp::directive` attributes into synthetic pragma tokens and parse them through the same paths.

`cp_parser_pragma` is the central context-sensitive switch. It rejects executable OpenMP directives in loop intervening code, rejects OpenMP inside `constexpr` functions, clears pending `declare simd` state before unrelated pragmas, enforces compound/statement/external context constraints, dispatches OpenMP/OpenACC statement constructs through `cp_parser_omp_construct`, handles GCC loop pragmas by stacking `ivdep`/`unroll`/`novector` and then parsing an iteration statement, and falls back to `c_invoke_pragma_handler` for generic external pragmas.

Transactional memory flow is localized. Transaction statement and function parsers save `parser->in_transaction`, parse optional attributes/noexcept, set a new transaction bitmask while parsing the body, and restore the old value. `cp_parser_transaction_cancel` validates `flag_tm`, relaxed/outer nesting, and then emits a TM abort call.

Implicit template parameter synthesis starts when placeholder function parameters require an abbreviated template. `synthesize_implicit_template_parm` calls `maybe_start_implicit_template`, temporarily moves to the template parameter scope, creates an artificial type template parameter named `auto:N`, attaches any constraint, updates `current_template_parms`, records implicit constraints, restores the entry function-parameter scope, and returns the synthesized declaration/index. `finish_fully_implicit_template` and `abort_fully_implicit_template` close or unwind this synthesized template scope.

## State

Parser state mutated in this chunk includes:

- `parser->omp_for_parse_state`: temporarily points at stack `omp_for_parse_data` during canonical loop parsing. It carries loop vectors, placeholders, original range-for declarations/inits, clause split arrays, depth counters, perfect-nesting/intervening-code flags, and failure state.
- `parser->omp_attrs_forbidden_p`: set while parsing some OpenMP structured bodies to diagnose mixing OpenMP attribute and pragma syntax on the same statement.
- `parser->omp_declare_simd`: points to a stack `cp_omp_declare_simd_data` while one or more `declare simd`/`declare variant` pragmas wait for the immediately following function declaration.
- `parser->oacc_routine`: points to stack `cp_oacc_routine_data` while `#pragma acc routine` waits for a function declaration or stores named-routine clauses.
- `parser->omp_metadirective_state`: temporarily points to metadirective body labels and a unique region number while reparsing each variant.
- `parser->in_transaction`: tracks lexical transactional-memory nesting and relaxed/outer bits.
- `parser->lexer` and lexer flags such as `in_pragma`, `in_omp_attribute_pragma`, and `in_omp_decl_attribute`: temporarily replaced for deferred token replay and attribute-as-pragma parsing.
- `parser->implicit_template_scope`, `parser->implicit_template_parms`, `parser->fully_implicit_function_template_p`, and `parser->num_template_parameter_lists`: maintain abbreviated function template synthesis state.

Global/frontend state touched here includes:

- `omp_requires_mask`: records `requires` clauses and marks target/offload use so later ordering diagnostics can be emitted.
- `scope_chain->omp_declare_target_attribute`, `scope_chain->omp_declare_variant_attribute`, and `scope_chain->omp_begin_assumes`: stacks for scoped `begin`/`end` OpenMP directives.
- `current_binding_level`, `current_template_parms`, `processing_template_decl`, `current_function_decl`, `current_class_type`, `current_namespace`, and symbol-table/offload state (`g->have_offload`, `offload_vars`) during declaration directives and implicit template construction.
- `generic_parm_count`: monotonically increments synthesized placeholder template parameter names.
- Static locals `already_called` in `c_parse_file` and `metadirective_region_count` in `cp_parser_omp_metadirective`.

Tree state produced here uses GCC frontend tree nodes such as `OMP_FOR`, `OMP_SIMD`, `OMP_LOOP`, `OMP_DISTRIBUTE`, `OMP_TASKLOOP`, `OMP_TEAMS`, `OMP_TARGET_*`, `OMP_SECTIONS`, `OMP_SINGLE`, `OMP_SCOPE`, `OMP_TASK`, `OMP_DISPATCH`, `OMP_METADIRECTIVE`, `OACC_*`, `TRANSACTION_EXPR`-related nodes, `BIND_EXPR`, `STATEMENT_LIST`, and declaration attributes.

## Dependencies

This chunk depends heavily on earlier parser infrastructure in the same file:

- Token APIs: `cp_lexer_peek_token`, `cp_lexer_consume_token`, `cp_lexer_nth_token_is`, save/rollback token APIs, lexer push/pop helpers, and pragma-kind decoding.
- Generic parsing APIs: expression, statement, declaration, type-id, declarator, initializer, attributes, template, and compound-statement parsers.
- OpenMP clause parsers defined earlier: `cp_parser_omp_all_clauses`, `cp_parser_oacc_all_clauses`, individual clause parsers, `cp_parser_omp_var_list`, and map/list helpers.
- Loop parsing from the previous chunk: `cp_parser_omp_loop_nest`, `cp_parser_next_tokens_can_be_canon_loop`, `check_omp_intervening_code`, range-for helpers, and the beginning of `insert_structured_blocks`.

Semantic dependencies outside this chunk include:

- OpenMP/OpenACC finishers and validators: `finish_omp_for`, `finish_omp_for_block`, `finish_omp_clauses`, `finish_omp_parallel`, `finish_omp_task`, `finish_omp_target`, `finish_omp_construct`, `finish_oacc_data`, `finish_oacc_host_data`, `c_finish_omp_*`, `c_omp_adjust_map_clauses`, `c_omp_instantiate_mappers`, `c_omp_split_clauses`, `c_oacc_split_loop_clauses`, `cp_check_omp_declare_reduction`, and `cp_check_omp_declare_mapper`.
- OpenMP context/trait helpers: `omp_lookup_tss_code`, `omp_lookup_ts_code`, `omp_check_context_selector`, `omp_context_selector_matches`, `omp_merge_context_selectors`, `omp_early_resolve_metadirective`, and `c_omp_categorize_directive`.
- GCC tree/block/scope helpers: `cp_walk_tree`, `push_stmt_list`, `pop_stmt_list`, `add_stmt`, `begin_omp_structured_block`, `finish_omp_structured_block`, `begin_omp_parallel`, `pushdecl`, `build_lang_decl`, `tree_cons`, `chainon`, `vec_safe_*`, `bitmap_*`, and `symtab_node`.
- Transactional memory helpers: `begin_transaction_stmt`, `finish_transaction_stmt`, `build_transaction_expr`, `parse_tm_stmt_attr`, `build_tm_abort_call`, and TM flags.
- Template helpers: `begin_scope`, `finish_template_type_parm`, `process_template_parm`, `combine_constraint_expressions`, `finish_member_template_decl`, and `end_template_decl`.
- PCH/preprocessor and pragma interfaces: `cp_lexer_get_preprocessor_token`, `c_common_pch_pragma`, `c_invoke_pragma_handler`, and `pragma_lex` consumers.

## Risks And Edge Cases

- The chunk starts mid-function. The visible `find_structured_blocks` logic depends on the previous-chunk `insert_structured_blocks` implementation preserving statement-list iterator validity and correctly wrapping intervening statements.
- `cp_parser_omp_for_loop` stores a pointer to stack parse data in `parser->omp_for_parse_state`. Every exit must restore `save_data`; early returns do this for parse failure, but future edits must keep that invariant.
- Loop-nest tree surgery is fragile: placeholder substitution, BIND flattening, `finish_omp_for_block`, and `fixup_blocks_walker` must preserve cleanup points, lexical scopes, range-for variables, and template BIND_EXPRs. The code deliberately avoids flattening likely-template BIND_EXPRs with null vars.
- Combined directive clause splitting relies on the correct `C_OMP_CLAUSE_SPLIT_*` index for each nested construct. A wrong index can silently attach clauses to the wrong OpenMP region.
- Several combined constructs allocate local `cclauses_buf` arrays and pass pointers through nested parser calls. Those arrays are valid only during the recursive parse; returned trees must not retain pointers to the array itself.
- `flag_openmp` versus `flag_openmp_simd` behavior is subtle. Many parsers skip full OpenMP constructs when `!flag_openmp` but still permit SIMD-only paths.
- Target data validation mutates or removes map clauses while iterating through a linked list. Incorrect `pc` handling could skip clauses or leave invalid map kinds.
- `omp_requires_mask` has ordering constraints. Target constructs in this chunk mark target use; later `requires` clauses can become invalid based on lexical order.
- Attribute-syntax OpenMP directives are replayed through synthetic lexers. Lexer flag restoration, source-position restoration, and buffer truncation are critical to avoid parsing later source under the wrong pragma/attribute mode.
- Metadirective parsing replays the same body tokens for multiple candidate directives. Any candidate parser that leaves unconsumed tokens without an error violates the post-parse assertion. Label renaming/state is tied to `parser->omp_metadirective_state`.
- `cp_parser_omp_dispatch` extracts `depend` clauses into a synthetic `OMP_TASK` but does not unlink them from `OMP_DISPATCH_CLAUSES` in the visible loop. Downstream handling must tolerate that linked-list sharing or another chunk must remove/ignore duplicates.
- `cp_finish_omp_declare_variant` contains detailed argument-index and interop-list encoding in declaration attributes. It depends on function parameter lists being available and stable; templates and dependent variants defer some checks.
- `cp_parser_omp_declare_reduction` reparses cached combiner/initializer tokens for multiple types and for class-scope pending inline definitions. Obstack cleanup, lexer push/pop, and function-scope/class-scope distinctions are easy to regress.
- `cp_parser_oacc_declare` treats namespace-scope and block-scope declarations differently and mutates `DECL_ATTRIBUTES`/offload symbol state. Local extern alias handling is explicitly called out in comments as questionable.
- `cp_parser_pragma` performs context diagnostics before skipping to EOL. Any new pragma case needs to choose a return value consistently: `true` when a statement was or should be considered consumed, `false` for declaration/standalone no-statement continuation.
- Transaction expression parsing sets `parser->in_transaction` before it knows whether the next expression was consumed as a `noexcept` condition or as the transaction body. Error recovery depends on restoring this state on all paths.
- Fully implicit template synthesis rewires `current_binding_level` chains. Error recovery through `abort_fully_implicit_template` must reconstruct the scope chain exactly or later declaration parsing will operate in the wrong scope.

## Unresolved Cross-Chunk References

- Lines before 50001 contain the definitions of `insert_structured_blocks`, `cp_parser_omp_loop_nest`, canonical loop init/condition/increment parsers, and `omp_for_parse_data` comments that fully explain the loop parser state used here.
- Earlier OpenMP clause parsers define the exact grammar, tree shapes, and duplicate-clause diagnostics for all clause masks used in this chunk.
- Earlier parser sections define `cp_parser_statement`, declaration parsing, expression parsing, template parsing, lexer save/replay helpers, and attribute parsing that are called throughout this chunk.
- OpenMP/OpenACC semantic finishers and validators are outside this file or outside this chunk, so this report cannot confirm final lowering semantics for constructed `OMP_*`/`OACC_*` trees.
- `cp_finalize_omp_declare_simd` and `cp_ensure_no_omp_declare_simd` are defined near the beginning of `parser.cc`; they complete the deferred-declare lifecycle visible here.
- `cp_finalize_oacc_routine` is visible here, but calls to it from normal declaration/function parsing occur earlier in the file.
- The C/OpenMP directive classification table `c_omp_directives` and enum definitions for `PRAGMA_OMP_*`, `PRAGMA_OACC_*`, `C_OMP_DIR_*`, and clause split indices are outside this chunk.
- Generated GTY details from `gt-cp-parser.h` are included at EOF but generated elsewhere.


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

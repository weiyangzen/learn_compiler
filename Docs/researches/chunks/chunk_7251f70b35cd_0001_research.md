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

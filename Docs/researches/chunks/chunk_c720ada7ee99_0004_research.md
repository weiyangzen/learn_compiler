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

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

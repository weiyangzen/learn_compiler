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

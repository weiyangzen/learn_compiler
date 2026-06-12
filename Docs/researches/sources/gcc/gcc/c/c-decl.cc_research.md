# Research: sources/gcc/gcc/c/c-decl.cc

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_c20d14690adf_0001: lines 1-8137
- chunk_9fe7121b4e61_0002: lines 8138-14376

## Synthesized Findings

### chunk_c20d14690adf_0001 lines 1-8137

# Chunk Research: chunk_c20d14690adf_0001

Source path: `sources/gcc/gcc/c/c-decl.cc`
Line range: 1-8137

## Scope Summary

This chunk is the opening and largest first section of GCC's C front-end declaration implementation. It defines declaration contexts, binding/scope data structures, lazy identifier binding hooks, label/goto tracking, file/function/block scope management, declaration redeclaration merging, builtin declaration handling, fuzzy name lookup, C23 standard attributes, declaration start/finish hooks, parameter and compound-literal helpers, and the beginning of `grokdeclarator`.

The chunk ends inside `grokdeclarator`, while building `FIELD_DECL` nodes. The rest of field handling, variable/function finalization inside `grokdeclarator`, parameter-list decoding, struct/enum/function definition handling, declaration-specifier accumulation, final cleanup, OpenMP reduction/mapper lookup, and loop-name helpers continue after this range.

## APIs and Entry Points

Externally visible or parser-facing APIs in this chunk include:

- `c_tree_size`: language hook sizing for `C_TOKEN_VEC` and front-end tree nodes.
- `add_stmt`: appends C/ObjC statements to `cur_stmt_list`, assigning locations and label flags.
- `c_print_identifier`: debug printer for an identifier's symbol, tag, and label bindings.
- `c_mark_decl_jump_unsafe_in_current_scope`: marks the current scope as containing declarations unsafe for jumps.
- `c_finish_incomplete_decl`: finalizes tentative incomplete file-scope array definitions.
- `record_inline_static`: records static declarations referenced by inline definitions for later diagnostics.
- Objective-C scope hooks: `objc_get_current_scope` and `objc_mark_locals_volatile`.
- Scope/pragma hooks: `global_bindings_p`, `old_style_parameter_scope`, `keep_next_level`, `set_float_const_decimal64`, `clear_float_const_decimal64`, `float_const_decimal64_p`, `declare_parm_level`, `push_scope`, `pop_scope`, `push_file_scope`, and `pop_file_scope`.
- C23 underspecified initializer hooks: `start_underspecified_init` and `finish_underspecified_init`.
- Statement-expression binding hooks: `c_bindings_start_stmt_expr` and `c_bindings_end_stmt_expr`.
- Binding-oracle/plugin helpers: `c_pushtag` and `c_bind`.
- Declaration and lookup APIs: `pushdecl`, `implicitly_declare`, `undeclared_variable`, `lookup_label`, `lookup_label_for_goto`, `declare_label`, `define_label`, `tag_exists_p`, `pending_xref_error`, `lookup_name`, and `lookup_name_fuzzy`.
- Switch/goto warning helpers exported to parser code: `c_get_switch_bindings`, `c_release_switch_bindings`, and `c_check_switch_jump_warnings`.
- Initialization/builtin hooks: `c_init_decl_processing`, `c_builtin_function`, `c_builtin_function_ext_scope`, and `c_simulate_builtin_function_decl`.
- Attribute diagnostics: `c_warn_unused_attributes` and `c_warn_type_attributes`.
- Empty-declaration/tag handling: `shadow_tag` and `shadow_tag_warned`.
- Declarator construction and declaration lifecycle: `quals_from_declspecs`, `build_array_declarator`, `set_array_declarator_inner`, `groktypename`, `grokgenassoc`, `start_decl`, `finish_decl`, `grokparm`, `push_parm_decl`, `mark_forward_parm_decls`, `build_compound_literal`, and `check_compound_literal_type`.

Important local helpers include `bind`, `bind_label`, `free_binding_and_advance`, `decl_jump_unsafe`, `update_label_decls`, `update_spot_bindings`, `pushtag`, `types_close_enough_to_match`, `match_builtin_function_types`, `diagnose_arglist_conflict`, `validate_proto_after_old_defn`, `locate_old_decl`, `previous_tag`, `maybe_mark_function_versioned`, `diagnose_mismatched_decls`, `merge_decls`, `duplicate_decls`, `warn_if_shadowing`, `implicit_decl_permerror`, `header_for_builtin_fn`, `make_label`, `warn_about_goto`, `check_earlier_gotos`, `lookup_tag`, `lookup_name_in_scope`, standard attribute handlers, `c_make_fname_decl`, `lookup_last_decl`, `c_decl_attributes`, `diagnose_uninitialized_cst_member`, `add_flexible_array_elts_to_size`, `check_bitfield_type_and_width`, `warn_variable_length_array`, `smallest_type_quals_location`, `add_decl_expr`, and `build_arg_spec_attribute`.

## Data Structures and State

The chunk establishes the core declaration state for the C front end:

- `enum decl_context` distinguishes ordinary declarations, function definitions, parameters, fields, typenames, and generic association typenames for `grokdeclarator`.
- `enum deprecated_states` controls suppression of deprecated/unavailable diagnostics when declaring deprecated or unavailable objects.
- `c_binding` represents a single binding of an identifier to a declaration, tag type, label, or `error_mark_node`. It links declarations in a scope with `prev` and namespace shadow chains with `shadowed`, and records depth, invisibility, nested rebinding, incomplete-array completion, struct-field state, and diagnostic location.
- `lang_identifier` gives each C identifier separate symbol, tag, and label binding chains.
- `c_tree_token_vec` and `lang_tree_node` extend GCC tree storage for C token vectors and language identifiers.
- `c_spot_bindings`, `c_goto_bindings`, and `c_label_vars` capture scope positions for goto, label, switch, and statement-expression diagnostics.
- `c_scope` models lexical scopes with outer links, function-scope links, bindings, debug `BLOCK` lists, depth, parameter/function-body flags, `FLOAT_CONST_DECIMAL64` pragma state, label/jump warning accelerators, and "keep block" state.
- `c_inline_static` records inline-definition references to static declarations that may require C99 inline diagnostics at translation-unit end.
- `c_struct_parse_info`, `c_struct_hasher`, `c_struct_htab`, and `struct_parse_info` start struct/union parsing and canonical-type support, though most struct completion logic is outside this chunk.

Global state initialized or mutated here includes `pending_invalid_xref`, prototype state for old-style definitions, `current_function_arg_info`, `parser_obstack`, `c_stmt_tree`, `in_statement`, `visible_builtins`, current-function return flags, `warn_about_return_type`, `undef_nested_function`, OpenMP declare-target/variant/assumes vectors, loop-name vectors, `current_scope`, `current_function_scope`, `file_scope`, `external_scope`, scope and binding freelists, `c_inline_statics`, `keep_next_level_flag`, `next_is_function_body`, `last_structptr_types`, and `in_underspecified_init`.

## Control Flow

Initialization starts in `c_init_decl_processing`: it initializes the parser, creates the external scope with `push_scope`, switches source location to `BUILTINS_LOCATION`, builds common C nodes and builtins, records `_Bool` and C `nullptr` state, installs `c_make_fname_decl`, starts filename decls, and optionally warns about keyword macros.

Scope control is centered on `push_scope` and `pop_scope`. `push_scope` either transitions the pending parameter scope into a function-body scope when `next_is_function_body` is set, or allocates/reuses a new `c_scope`, inherits `FLOAT_CONST_DECIMAL64`, sets depth, and installs it as `current_scope`. `pop_scope` first updates label/goto binding snapshots, optionally builds a debug `BLOCK`, chooses a context (`current_function_decl`, translation-unit decl, or the new block), restores identifier namespace chains for every binding, emits unused/undefined label and unused variable diagnostics, handles nested-function-not-defined diagnostics, records debug decls, chains subblocks into outer scopes, restores `current_function_scope`, and returns the finished block.

File-scope control wraps this with `push_file_scope` and `pop_file_scope`. `push_file_scope` creates the file scope once, starts `__func__`-family declarations, and binds visible implementation-namespace builtins. `pop_file_scope` unwinds missing braces back to file scope, finishes filename declarations, diagnoses inline static references, optionally writes PCH and stops further cleanup, pops the file scope, and applies pending weak pragmas.

Binding flow uses `bind` as the primitive. It allocates a `c_binding`, links it into the scope binding list, marks jump-unsafe scopes when needed, and inserts it into the correct identifier namespace chain. `pushdecl` is the main declaration insertion path: it sets contexts for local declarations, handles anonymous declarations, detects same-scope redeclarations, handles external-scope compatibility for declarations with linkage, supports C function multiversioning sets, calls `duplicate_decls`/`merge_decls`, emits shadow warnings, records typedef metadata, binds the declaration, and attaches incomplete variables to incomplete record/union/enum types for later completion.

Redeclaration control flows through `diagnose_mismatched_decls`, `merge_decls`, and `duplicate_decls`. `diagnose_mismatched_decls` checks kind mismatches, enumerator redeclarations, compatible types, builtin redeclarations, old-style/prototype conflicts, typedef redefinitions, function definition/linkage conflicts, thread-local mismatches, variable definition/linkage conflicts, visibility conflicts, attribute mismatches, parameter redefinitions, enum/integer mismatches, and redundant declarations. `merge_decls` then merges attributes, composite types, layout, source locations, initialization, constexpr/threadprivate state, assembler names, visibility, inline/external semantics, builtin metadata, target/optimization options, function body metadata, used/read/preserve bits, commonness, RTL, and most decl fields from the new declaration into the old one. `duplicate_decls` drives both and frees the discarded new node.

Label and jump diagnostics maintain "spot binding" snapshots. `lookup_label`, `declare_label`, and `define_label` create or update `LABEL_DECL`s and `c_label_vars`. Forward gotos are stored until label definition, and later gotos check saved `decls_in_scope`. `update_label_decls`, `check_earlier_gotos`, `lookup_label_for_goto`, and `c_check_switch_jump_warnings` diagnose jumps into variably modified type scopes, OpenMP `allocate` allocations, initialized automatic variables under `-Wjump-misses-init`, and statement expressions.

Name lookup has three levels. Direct namespace lookup uses `I_SYMBOL_BINDING`, `I_TAG_BINDING`, and `I_LABEL_BINDING`, each optionally invoking `c_binding_oracle` exactly once per identifier namespace. `lookup_name` returns the visible symbol binding and records typedef use. `lookup_tag` handles tag kind mismatches with delayed `pending_invalid_xref` diagnostics. `lookup_name_fuzzy` searches function-like macros, known C standard library names, missing option-defined builtins, visible scope bindings, macro names, and typename-starting keywords to produce diagnostic suggestions.

Declaration construction uses `start_decl` and `finish_decl`. `start_decl` calls `grokdeclarator` in `NORMAL` context, evaluates VLA side-effect expressions, warns about odd `main` or missing variable declarations, validates initializer legality, marks initialized decls before parsing the initializer, assigns tentative commonness, applies attributes with `c_decl_attributes`, handles `gnu_inline`, inline static restrictions, Objective-C checks, target-version declarations, and optionally pushes the decl. `finish_decl` applies asm renaming pragmas, stores initializer values, completes unknown-size arrays from initializers, converts suitable braced arrays to strings, updates flexible-array sizes, verifies static/thread storage type contexts, lays out declarations, sets builtin/user assembler names, applies weak pragmas and visibility, emits file-scope declarations or local `DECL_EXPR`s, handles VLA lifetime `BIND_EXPR`s, installs cleanup attributes, diagnoses C++-compat const initialization issues, materializes implicit OpenMP declare-target attributes, lowers local alignment, and fires `PLUGIN_FINISH_DECL`.

The visible part of `grokdeclarator` parses declaration specifiers and the nested declarator stack. It normalizes C23 `auto` parameter errors, accumulates VLA side-effect expressions, extracts the identifier and first non-attribute declarator kind, validates enum underlying-type contexts, handles function-definition context, suppresses deprecated/unavailable diagnostics where requested, rejects variably modified file-scope declarations, diagnoses implicit `int`, computes qualifier/address-space state, validates storage classes across function definitions, parameters, fields, typenames, file scope, and function scope, then walks array/function/pointer/attribute declarator layers. Array handling checks void/function elements, incomplete elements, VLA and file-scope rules, zero/negative/too-large bounds, sanitizer VLA instrumentation, flexible array members, `[*]`, zero-length arrays, and parameter array `static`/qualifier rules. Function handling validates return types, decodes argument lists through `grokparms`, applies return qualifiers, builds function types, and attaches parameter-list-local tag contexts. Pointer handling applies pointed-to qualifiers and creates artificial `TYPE_DECL`/`BIND_EXPR` evaluation points for anonymous variably modified pointed-to types. After the loop, the visible code handles address spaces, bit-fields, `_Alignas`, typedef/type-name returns, top-level `void`, parameter-array/function adjustment to pointer types, parameter promotion state, and begins field declaration validation.

## Dependencies

This chunk depends heavily on GCC tree, diagnostic, parser, target, and middle-end APIs included at the top of the file:

- Tree construction and mutation: `build_decl`, `make_node`, `tree_cons`, `build_stmt`, `build1`, `build2`, `build3`, `fold_build2_loc`, `c_build_array_type`, `c_build_pointer_type`, `c_build_function_type`, `c_build_qualified_type`, `composite_type`, `layout_type`, `layout_decl`, `relayout_decl`, `complete_array_type`, and many `TREE_*`, `DECL_*`, `TYPE_*`, and `C_DECL_*` macros.
- Diagnostics: `error`, `error_at`, `warning`, `warning_at`, `pedwarn`, `pedwarn_c90`, `pedwarn_c99`, `pedwarn_c23`, `permerror_opt`, `inform`, `auto_diagnostic_group`, rich locations, spelling hints, missing-header fix-its, and option-specific warning suppression.
- Parser/preprocessor state: `input_location`, `parse_in`, `c_parse_init`, `current_function_decl`, `cur_stmt_list`, statement-list builders, `start_fname_decls`, `finish_fname_decls`, `fname_as_string`, `cpp_lookup`, and macro spelling helpers.
- Attribute machinery: `decl_attributes`, `targetm.merge_decl_attributes`, `diagnose_mismatched_attributes`, standard and GNU attribute handlers, `lookup_attribute`, `remove_attribute`, `attribute_ignored_p`, and scoped attribute tables.
- Builtin machinery: `c_common_nodes_and_builtins`, `builtin_decl_explicit_p`, `set_builtin_decl_declared_p`, `set_builtin_decl_implicit_p`, `copy_decl_built_in_function`, `copy_attributes_to_builtin`, `builtin_structptr_types`, builtin enum codes, and standard-library header lookup helpers.
- Linkage/output/codegen: `rest_of_decl_compilation`, `make_decl_rtl`, `COPY_DECL_RTL`, `c_determine_visibility`, `merge_weak`, weak/renaming pragmas, `set_user_assembler_name`, `set_builtin_user_assembler_name`, symbol table and cgraph APIs, function-version APIs, target-specific mangle/lower-alignment hooks, and plugin callbacks.
- OpenMP/offload: OpenMP attribute names, `c_maybe_parse_omp_decl`, `omp_mappable_type`, `offload_vars`, `ENABLE_OFFLOADING`, and `g->have_offload`.
- Objective-C hooks: `objc_volatilize_decl`, `objc_check_global_decl`, `objc_check_decl`, `objc_diagnose_private_ivar`, and dialect checks.
- Sanitizer and type-context checks: `ubsan_instrument_vla`, `sanitize_flags_p`, `verify_type_context`, `record_types_used_by_current_var_decl`, `complete_flexible_array_elts`, and flexible-array helpers.

## Risks and Edge Cases

- Binding chains are manually mutated in several places. Incorrect `depth`, `shadowed`, `nested`, `invisible`, or saved `u.type` handling can corrupt normal lookup, external-scope compatibility checks, debug info, or redeclaration diagnostics.
- `pop_scope` both diagnoses and restores global identifier state. A missing `BLOCK` when `scope->bindings` exist, or a bad `nested` flag, can drop declarations from debug info or leave stale identifier bindings visible.
- External-scope compatibility is intentionally distinct from visible-scope type state. The `b->u.type` save/restore path is subtle, especially for builtins, block-scope extern declarations, incomplete arrays, and inner-scope completions.
- `merge_decls` performs broad `memcpy` over tree declaration structures while preserving selected fields. Any new decl field added elsewhere in GCC may need explicit preservation or merge logic here.
- Builtin redeclarations are accepted, rejected, or warned under many special cases. Header fix-it diagnostics depend on `header_for_builtin_fn`, and mismatches in `last_structptr_types` can affect later FILE-like builtin compatibility.
- Function multiversioning changes bindings to point at a default version while linking cgraph version nodes. Overlap/disjoint checks and target support gates are outside this chunk and must stay consistent.
- Goto/switch diagnostics rely on scope snapshots rather than collecting full declaration lists at every label/goto. Bugs in `update_spot_bindings`, statement-expression counters, or `has_jump_unsafe_decl` can miss required diagnostics or emit stale ones.
- C23 features in this chunk, including underspecified object initializers, `constexpr`, enum underlying types, standard attributes, `typeof(nullptr)`, and changed array/qualifier rules, interact with older dialect warning paths.
- VLA handling has several side-effect evaluation paths: direct `add_stmt`, artificial `TYPE_DECL`/`DECL_EXPR`, `BIND_EXPR` through `add_decl_expr`, and UBSan instrumentation. Wrong placement can evaluate sizes too early, too late, more than once, or outside the intended control-flow dominance.
- `finish_decl` can emit declarations, add local `DECL_EXPR`s, install cleanups, update OpenMP offload state, and invoke plugins. Changes here have a broad behavioral surface beyond declaration parsing.
- The chunk boundary is inside `grokdeclarator`; conclusions about final field, function, and variable creation must be reconciled with the continuation after line 8137.

## Unresolved Cross-Chunk References

- `grokdeclarator` continues after line 8137. The rest of field validation, final `FIELD_DECL` construction details, function declaration construction, variable declaration construction, storage/linkage finalization, register/volatile-field handling, C++-compat anonymous-type warnings, and the final return are outside this chunk.
- `grokparms` is only forward-declared and called here; its implementation starts after this chunk and is required to fully understand function parameter type construction, old-style argument lists, and `current_function_arg_info`.
- Struct/union/enum lifecycle functions such as `start_struct`, `grokfield`, `finish_struct`, `start_enum`, `finish_enum`, and enumerator construction are outside the range, although this chunk defines state and helpers they depend on.
- Function definition flow (`start_function`, parameter storage, label context updates, `finish_function`, and function context push/pop) is outside this range, but visible state such as `current_function_arg_info`, `warn_about_return_type`, return flags, and `undef_nested_function` is prepared here.
- Declaration-specifier builder functions (`build_c_parm`, `build_*_declarator`, `build_null_declspecs`, `declspecs_add_*`, and `finish_declspecs`) are outside this chunk; this chunk consumes their `c_declspecs` and `c_declarator` outputs.
- Final translation-unit cleanup (`c_parse_final_cleanups`, global declaration writing, incomplete record handling) is outside this range, but `c_finish_incomplete_decl`, `check_inline_statics`, `incomplete_record_decls`, tentative definitions, and debug contexts feed into it.
- OpenMP reduction/mapper lookup and loop-name helpers are later in the file; this chunk only contains shared binding and attribute infrastructure used by those later APIs.


### chunk_9fe7121b4e61_0002 lines 8138-14376

# Chunk Research: chunk_9fe7121b4e61_0002

Source path: `sources/gcc/gcc/c/c-decl.cc`
Line range: 8138-14376

## Scope

This chunk covers the back half of C declaration handling in GCC's C front end. It begins inside the final declaration-building branch of `grokdeclarator` and then covers parameter-list decoding, tag cross references, struct/union and enum completion, function definition start/parameter/body finalization, declaration-specifier accumulation, final parse cleanup, OpenMP declaration helper bindings, and C2Y named loop/switch statement support. The chunk ends at the generated GC include `gt-c-c-decl.h`.

## APIs and Entry Points

- `grokparms`, `build_arg_info`, and `get_parm_info` convert parser parameter-scope bindings into `c_arg_info`, including parameter decls, tag declarations, ancillary enum/type decls, pending VLA-size expressions, ellipsis state, and C23 empty-parameter-list tracking.
- `parser_xref_tag`, `xref_tag`, and `start_struct` manage struct/union/enum tag lookup, forward references, C23 redefinition semantics, tag attributes, `C_TYPE_BEING_DEFINED`, and `struct_parse_info` nesting.
- `grokfield`, `finish_struct`, `verify_counted_by_for_top_anonymous_type`, and helper routines process fields, bit-fields, anonymous aggregates, duplicate names, flexible arrays, `counted_by`, storage order, `may_alias`, type canonicalization, incomplete variable relayout, debug type emission, and C++ compatibility diagnostics.
- `start_enum`, `finish_enum`, `build_enumerator`, `c_simulate_enum_decl`, and `c_simulate_record_decl` create and finish enum/record types, enumerator decls, fixed-underlying C23 enums, simulated declarations for language hooks, and final enum layout.
- `start_function`, `store_parm_decls_from`, `store_parm_decls`, `temp_store_parm_decls`, `temp_pop_parm_decls`, and `finish_function` handle function definition creation, prototype reconciliation, parameter declaration storage, function statement tree setup, return/unused diagnostics, genericization, and cgraph finalization.
- `check_for_loop_decls`, `c_push_function_context`, `c_pop_function_context`, `current_stmt_tree`, `identifier_global_value`, `identifier_global_tag`, `names_builtin_p`, `c_linkage_bindings`, and `record_builtin_type` expose scope, function-context, global-binding, builtin-detection, and builtin-type registration services.
- `build_c_parm`, `build_attrs_declarator`, `build_function_declarator`, `build_id_declarator`, `make_pointer_declarator`, `build_null_declspecs`, `declspecs_add_addrspace`, `declspecs_add_qual`, `declspecs_add_type`, `declspecs_add_scspec`, `declspecs_add_attrs`, `declspecs_add_alignas`, and `finish_declspecs` build parser-side declaration structures and normalize declaration specifiers into GCC tree types.
- `c_parse_final_cleanups`, `c_register_addr_space`, `c_omp_reduction_*`, `c_omp_mapper_*`, `c_omp_scan_mapper_bindings`, `c_check_in_current_scope`, `c_get_loop_names`, `c_release_loop_names`, and `c_finish_bc_name` cover end-of-translation-unit cleanup, address-space keyword registration, OpenMP reduction/mapper lookup storage, and named break/continue validation.

## Control Flow

The opening lines finish `grokdeclarator` behavior for fields, functions, and variables. Field declarations reject incomplete types, convert typedef-carried flexible array members to a distinct zero-based range type, apply qualifiers, build `FIELD_DECL`s, and preserve bit-field and variable-size state. Function declarations validate storage classes, build `FUNCTION_DECL`s, apply attributes and inline/noreturn semantics, compute `DECL_EXTERNAL` and `TREE_PUBLIC`, record `current_function_arg_info` for definitions, and check invalid extern redeclarations against hidden file-scope statics. Variable declarations handle `constexpr` restrictions, type qualification, extern/static linkage checks, `VAR_DECL` construction, tentative TLS model setup, register flags, alignas, volatile-field addressability, and C++ compatibility warnings for anonymous public static aggregate/enum variables.

Parameter-list processing then drains the current parameter scope. `get_parm_info` removes bindings from `current_scope`, recognizes the special sole `void` parameter case, reverses valid parameters and type lists, collects tags and ancillary declarations, restores shadowed identifier/tag bindings, and records pending size expressions. `grokparms` later validates those lists for declarations or definitions, turning C23 `()` into `(void)`, diagnosing incomplete definition parameters, identifier-list declarations, and non-prototype declarations.

Tag and aggregate handling follows a start/finish pattern. `parser_xref_tag` looks up visible tags, handles C23 in-progress definitions by consulting `previous_tag`, applies standard attributes to existing tag refs, or creates forward-reference tree nodes. `start_struct` selects or creates the current-scope struct/union node, rejects ordinary and nested redefinitions outside C23's later consistency path, marks the type being defined, records `flag_pack_struct`, and installs a fresh `c_struct_parse_info`. `grokfield` feeds field declarators through `grokdeclarator`, records bit-field widths in `DECL_INITIAL`, and arranges C++ compatibility field-binding cleanup.

`finish_struct` is the main aggregate finalizer. It checks empty/no-named-member pedantic cases, stamps field contexts, derives aggregate flags from member qualifiers and variable-size/variably-modified state, validates flexible array positions, propagates `TYPE_INCLUDES_FLEXARRAY`, detects duplicate fields with a small-list path or hash table path, applies scalar storage order, lays out the type, rewrites bit-field types to their actual precision, sorts large named field lists for lookup, propagates final fields and flags to type variants, checks transparent-union validity, reconciles C23 compatible redefinitions via `comptypes_same_p`, fixes `may_alias` pointer variants, assigns canonical aggregate types in C23 through `c_struct_htab`, emits debug type info, relayouts incomplete vars, emits DECL_EXPRs for VLA-containing aggregates, restores enclosing `struct_parse_info`, and verifies `counted_by` attributes.

Enum processing mirrors that lifecycle. `start_enum` finds or creates the enum type, supports fixed underlying types, detects nested/redeclaration cases, initializes `c_enum_contents`, and applies short-enum packing. `build_enumerator` validates/folds explicit values, supplies default sequential values, enforces fixed-underlying bounds, handles C23/redeclaration type choices, computes the next value with overflow widening where possible, builds a `CONST_DECL`, and pushes it. `finish_enum` computes min/max and underlying type, finalizes enumerator types and values, stores language-specific min/max metadata, propagates enum layout to variants, emits debug type info, finishes incomplete variables, and checks C23 redefinition compatibility.

Function definition flow starts in `start_function`. It resets per-function return and switch state, calls `grokdeclarator` in `FUNCDEF` mode, evaluates nested VLA type expressions, applies attributes, repairs incomplete return types to `void`, reconciles old declarations/prototypes and external builtins, issues prototype/missing-declaration/main warnings, applies weak pragmas and function multiversioning checks, pushes the function declaration, installs access attributes derived from parameters, opens a parameter scope, creates the artificial `RESULT_DECL`, and starts predefined function-name decls. `store_parm_decls` chooses new-style or old-style parameter storage, writes aux info, allocates `struct function`, pushes the statement list, and emits pending size expressions after fixing label contexts. `finish_function` closes the statement tree, handles implicit `main` return, emits return and unused diagnostics, sets visibility and inline-limit flags, genericizes/finalizes non-nested functions or registers nested ones, releases language data, clears `cfun`, sends plugin callbacks, and clears `current_function_decl`.

The declaration-specifier code accumulates parser tokens into `c_declspecs`. `declspecs_add_type` is a large compatibility matrix for reserved type keywords and modifiers, including `long`, `short`, signedness, `_Complex`, `_Sat`, `__auto_type`, `__intN`, `_BitInt`, decimal float, fixed-point, and C23 `auto`. `declspecs_add_scspec` performs a similar matrix for storage-class and thread/constexpr combinations. `finish_declspecs` resolves default int, C23 auto deduction, complex defaults, target-supported scalar families, fixed-point saturation, decimal floating support, `_BitInt` precision, and postfix standard attributes into `specs->type`.

End-of-file cleanup runs after parsing. `c_parse_final_cleanups` skips PCH generation, switches timing phases, lets ObjC emit global declarations, pops the external scope into `ext_block`, optionally collects source references for Ada spec dumping, wraps up all translation-unit and external declarations, processes same-body aliases for multiversioning, frees C-only attribute access language data outside LTO, and clears `ext_block`.

The final section registers C address-space keywords, stores synthetic OpenMP reduction/mapper declarations in ordinary C bindings with artificial `VAR_DECL`s, scans offload bodies to add mapper-binding clauses for aggregate-typed uses, and implements named loops/switches. Named construct handling records trailing labels before loop/switch statements in `loop_names`, builds a hash map after 16 entries, releases those names after parsing, and resolves `break name` or `continue name` with diagnostics, fix-it hints, validity checks, and usage marking.

## State and Data Structures

- Global parser/scope state is central: `current_scope`, `file_scope`, `external_scope`, `current_function_scope`, `current_function_decl`, `current_function_arg_info`, `current_function_prototype_*`, `c_stmt_tree`, `c_switch_stack`, `loop_names`, and `loop_names_hash`.
- Tree flags and fields carry semantic state: `DECL_EXTERNAL`, `TREE_PUBLIC`, `TREE_STATIC`, `TREE_READONLY`, `TREE_THIS_VOLATILE`, `C_DECL_VARIABLE_SIZE`, `C_DECL_REGISTER`, `DECL_ARG_TYPE`, `DECL_INITIAL`, `TYPE_FIELDS`, `TYPE_LANG_SPECIFIC`, `TYPE_CANONICAL`, `TYPE_MAIN_VARIANT`, `TYPE_NEXT_VARIANT`, `C_TYPE_FIELDS_*`, `TYPE_INCLUDES_FLEXARRAY`, `C_TYPE_BEING_DEFINED`, and enum underlying/min/max fields.
- `c_arg_info` stores parameter decls, tag vectors, type lists, ancillary decls, pending VLA sizes, VLA-unspecified state, named-args stdarg state, and C23 empty-parentheses state.
- `c_struct_parse_info` tracks enclosing-aggregate C++ compatibility metadata: field bindings to clear, typedefs seen, types defined inside structs, and original reference location.
- `c_enum_contents` tracks active enum construction through `enum_next_value`, `enum_type`, and overflow state.
- `c_declspecs` is incrementally mutated by declaration-specifier builders: storage class, type keyword, modifier flags, qualifiers, address space, alignas, constexpr/thread state, postfix attrs, source locations, default-int marker, and C23 auto marker.
- `ext_block` is a GC-visible holder for the popped external scope during final cleanup.

## Dependencies

This chunk depends heavily on GCC tree infrastructure and C front-end helpers: `build_decl`, `build_*_type`, `layout_type`, `layout_decl`, `pushdecl`, `bind`, `lookup_tag`, `lookup_name`, `lookup_name_in_scope`, `previous_tag`, `comptypes`, `composite_type`, `decl_attributes`, `c_decl_attributes`, `c_build_qualified_type`, `verify_type_context`, `c_type_variably_modified_p`, `c_flexible_array_member_type_p`, `lookup_field`, and diagnostic functions such as `error_at`, `warning_at`, `pedwarn*`, and `permerror_opt`.

It also integrates with target and middle-end services: `targetm`, type canonicalization, debug hooks, `rest_of_type_compilation`, `rest_of_decl_compilation`, `allocate_struct_function`, `c_genericize`, `cgraph_node`, `symtab`, plugin callbacks, `timevar_*`, Ada spec dumping, ObjC hooks, OpenMP mapper utilities, and generated GC traversal support through `gt-c-c-decl.h`.

## Risks and Edge Cases

- The chunk starts mid-function inside `grokdeclarator`; behavior at lines 8138-8471 depends on earlier local variables (`type`, `storage_class`, `initialized`, `declspecs`, `declarator`, `arg_info`, `type_quals`, `orig_qual_type`, `alignas_align`, etc.) and earlier validation not visible here.
- Flexible array handling is spread across declarator construction, field processing, and aggregate finalization. Incorrect ordering could misclassify `[0]`, `[1]`, and `[]` arrays, especially with `-fstrict-flex-arrays`, anonymous aggregates, unions, and `TYPE_INCLUDES_FLEXARRAY`.
- `counted_by` verification depends on final aggregate shape and anonymous aggregate propagation. Attribute removal on error mutates `DECL_ATTRIBUTES`, so downstream consumers must not assume the original attribute list survives.
- C23 redefinition and canonicalization paths use `previous_tag`, structural equality, `c_struct_htab`, and variant/pointer canonical updates. Variably modified aggregate types are excluded from canonical hash sharing and require careful DECL_EXPR emission.
- Old-style function definitions remain compatibility-heavy: implicit-int parameters, previous prototype reconciliation, promoted argument diagnostics, and pending VLA-size label-context repair all affect later gimplification.
- `finish_function` has an early return if ObjC emits after global info is ready and `cgraph_node::add_new_function` is used. Cleanup after that point differs from the normal finalization path.
- `declspecs_add_type` and `finish_declspecs` encode many pairwise constraints and target-dependent fallbacks. Adding a type keyword or modifier requires updating multiple places consistently.
- OpenMP reduction/mapper declarations are represented as artificial `VAR_DECL`s in regular scopes with payloads in `DECL_INITIAL`; binding shadow chains and type comparison semantics are therefore part of the lookup contract.
- Named break/continue support relies on labels immediately preceding loop/switch statements and on `loop_names` stack discipline. `c_release_loop_names` must receive exactly the count returned by `c_get_loop_names` to avoid stale hash entries or truncated state.

## Unresolved Cross-Chunk References

- The beginning of `grokdeclarator` and earlier declaration pipeline are outside this chunk. Earlier code defines how declarator forms are parsed, how `type`, attributes, storage classes, VLA expressions, and `arg_info` are created before the final field/function/variable branches here.
- Scope machinery such as `push_scope`, `pop_scope`, `bind`, `free_binding_and_advance`, `I_SYMBOL_BINDING`, `I_TAG_BINDING`, `B_IN_CURRENT_SCOPE`, and `pushdecl` is referenced but implemented earlier or elsewhere.
- Attribute semantics for `counted_by`, `strict_flex_array`, `may_alias`, `gnu_inline`, `access`, storage order pragmas, and target versioning depend on helpers outside this range.
- Parser callers for `start_struct`/`finish_struct`, `start_enum`/`finish_enum`, `start_function`/`store_parm_decls`/`finish_function`, declaration-specifier builders, OpenMP helper registration, and named loop/switch APIs are outside this chunk.
- ObjC, Ada spec dumping, OpenMP nested mapper discovery, cgraph/symtab finalization, debug hooks, and generated GC metadata are integrated here but implemented in other files.


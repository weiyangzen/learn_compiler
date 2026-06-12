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

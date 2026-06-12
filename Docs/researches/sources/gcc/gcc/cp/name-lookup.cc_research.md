# Research: sources/gcc/gcc/cp/name-lookup.cc

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_a1c4162c35a0_0001: lines 1-9019
- chunk_f0d368dcd699_0002: lines 9020-9835

## Synthesized Findings

### chunk_a1c4162c35a0_0001 lines 1-9019

# Chunk Research: chunk_a1c4162c35a0_0001

Source path: `sources/gcc/gcc/cp/name-lookup.cc`
Line range: 1-9019

## Scope

This chunk covers almost all of GCC cp front-end C++ name lookup implementation up to the start of `push_to_top_level`. It defines the core namespace/class/local binding machinery, module-aware binding vectors, ordinary and qualified lookup, argument-dependent lookup, using-declaration/directive handling, scope stack management, fuzzy name suggestions, tag declaration insertion, and the beginning of temporary top-level scope saving.

The source file continues after this chunk. This report intentionally does not describe the later implementation beyond line 9019 except where this chunk exposes a direct forward reference.

## Main APIs and Entry Points

- `lookup_name(tree name, LOOK_where where, LOOK_want want)` and `lookup_name(tree name)` implement ordinary unqualified lookup across block, class, and namespace scopes. They query the binding oracle, special-case conversion operators, walk `IDENTIFIER_BINDING` chains via `outer_binding`, and fall back to namespace lookup via `name_lookup::search_unqualified`.
- `lookup_qualified_name(tree scope, tree name, LOOK_want want, bool complain)` and its string overload implement qualified lookup into namespaces, enums, and class types. Namespace lookup routes through `qualified_namespace_lookup` and the `name_lookup` helper.
- `lookup_arg_dependent(tree name, tree fns, vec<tree, va_gc> *args, bool tentative)` performs ADL. It delegates to `name_lookup::search_adl`, which discovers associated namespaces/classes/types and merges matching function overloads.
- Namespace binding APIs include `get_namespace_binding`, `set_global_binding`, `pushdecl_namespace_level`, `mergeable_namespace_slots`, `add_mergeable_namespace_entity`, `import_module_binding`, `set_module_binding`, `add_module_namespace_decl`, and `walk_namespace_bindings`.
- Class/member lookup APIs include `get_class_binding_direct`, `get_class_binding(tree klass, tree name, bool want_type)`, `find_member_slot`, `add_member_slot`, `set_class_bindings`, `insert_late_enum_def_bindings`, `lookup_class_binding`, `pushdecl_class_level`, and `push_class_level_binding`.
- Declaration insertion is centered on `pushdecl(tree decl, bool hiding)`, `maybe_push_decl`, `push_binding`, `pop_local_binding`, `push_local_binding`, `supplement_binding`, and `update_binding`.
- Scope stack management is provided by `begin_scope`, `push_binding_level`, `leave_scope`, `resume_scope`, `push_scope`, `pop_scope`, `push_inner_scope`, `pop_inner_scope`, `pushlevel_class`, and `poplevel_class`.
- Using handling includes `lookup_using_decl`, `do_class_using_decl`, `finish_nonmember_using_decl`, `push_using_decl_bindings`, `finish_using_directive`, and imported using helper `add_imported_using_namespace`.
- Diagnostics and suggestions include `diagnose_name_conflict`, `check_local_shadow`, `suggest_alternatives_for`, `suggest_alternatives_in_other_namespaces`, `maybe_suggest_missing_header`, `suggest_alternative_in_explicit_scope`, `suggest_alternative_in_scoped_enum`, and `lookup_name_fuzzy`.
- Tag/type declaration handling includes `lookup_elaborated_type`, `maybe_process_template_type_declaration`, and `pushtag`.
- Top-level instantiation support begins with `scope_chain`, `store_binding`, `store_bindings`, `store_class_bindings`, `free_saved_scope`, and the first allocation/reuse block of `push_to_top_level`.

## Binding Representations

- Namespace bindings live in `DECL_NAMESPACE_BINDINGS(ns)`, a hash table keyed by identifier hash. Each slot may be a direct binding, a `STAT_HACK` overload node containing separate value/type bindings, or a `BINDING_VECTOR` for module-aware current/imported/global/partition bindings.
- `binding_slots` defines fixed vector slots: `BINDING_SLOT_CURRENT`, `BINDING_SLOT_GLOBAL`, and `BINDING_SLOT_PARTITION`; imported module bindings occupy additional sorted clustered slots.
- `stat_hack` encodes a value binding plus a separate type binding in an `OVERLOAD` node marked with `OVL_LOOKUP_P`. Flags on the stat hack track hidden declarations, visibility, global/partition mergeability, and internal-declaration presence.
- Local and class bindings use `cxx_binding`, linked through `IDENTIFIER_BINDING(id)`. `LOCAL_BINDING_P`, `INHERITED_VALUE_BINDING_P`, and `HIDDEN_TYPE_BINDING_P` record scope class, base-class origin, and hidden tag/type state.
- Class member lookup uses `CLASSTYPE_MEMBER_VEC`, a sorted vector of member bindings. It stores function overloads, non-function declarations, conversion-operator marker entries, `STAT_HACK` pairs, and special overload nodes for C++26 name-independent declarations.

## Control Flow

### Namespace lookup

`name_lookup` is the central stateful lookup helper. Construction preserves any active lookup state, and destruction restores lookup marker bits. It tracks the requested name, accumulated value/type results, `LOOK_want` filters, tentative module-streaming mode, dedup state, and a scope vector reused to mark visited namespaces/classes.

Qualified namespace lookup first searches the exact namespace and inline children with `search_namespace`, then optionally follows using directives with `search_usings`. It uses `LOOKUP_SEEN_P` and `LOOKUP_FOUND_P` on tree nodes to avoid cycles and repeated work. Unqualified namespace lookup builds a queue of candidate namespaces from the current namespace, inline namespaces, and using directives, then ascends common ancestors until a match is found or global scope is reached.

For module-aware namespace slots, `search_namespace_only` and ADL scanning walk `BINDING_VECTOR` clusters. They inspect the current slot first, then imported module slots whose module IDs are visible in `get_import_bitmap()` or instantiation-path bitmaps. Lazy slots call `lazy_load_binding` before extracting declarations.

### ADL

`search_adl` first walks argument expressions/types to collect associated classes and namespaces. `adl_type` handles pointer-to-member, reflection `std::meta::info`, class/union, function/method, pointer/reference/array, enum, language placeholder, and pack expansion types. `adl_class` completes class types unless `tentative` is set, walks bases, associated enclosing classes, template arguments, and namespaces. `adl_namespace_fns` then searches collected namespace bindings for functions visible through imports, instantiation paths, or same-module associations, and `adl_class_fns` adds hidden friends.

### Class lookup

`get_class_binding_direct` performs immediate class member lookup without lazy special-function declaration. For complete classes, it binary-searches `CLASSTYPE_MEMBER_VEC`; for incomplete or vector-less classes it falls back to linear scans of member vectors and `TYPE_FIELDS`, including anonymous aggregates. Conversion operators are stored under `conv_op_identifier` and filtered with `extract_conversion_operator`.

`maybe_lazily_declare` triggers module pending loads and lazy constructors, destructors, and assignment operators before the public `get_class_binding` lookup. `find_member_slot` and `add_member_slot` maintain overload slots, including the conversion-operator marker chain.

`set_class_bindings` counts and appends non-function fields, recursing through anonymous aggregates, sorts with `member_name_cmp`, and coalesces duplicates with `member_vec_dedup`. Dedup handles type/value stat hacks, dependent using declarations, overloads, and name-independent declarations.

### Declaration insertion

`pushdecl` determines the active non-class/non-cleanup level, finds old namespace or local bindings, detects duplicate declarations and hidden builtins, checks imported module overrides, performs shadow diagnostics, and finally updates the binding through `update_binding`. It also updates identifier type values, extern "C" tracking, incomplete variable registration, local extern aliases, and mergeable module slots.

`update_binding` is the low-level merge routine for non-class scopes. It handles implicit typedef/type hiding, overload insertion, namespace alias equivalence, variable redeclarations, type redeclarations, hidden bindings, and creation/updating of stat-hack slots.

`supplement_binding` is the analogous helper for adding a declaration to an existing local/class `cxx_binding`. It implements the C++ "struct stat" separate type/value rule, typedef equivalence, extern block-scope redeclarations, namespace alias redeclarations, C++26 name-independent declarations, using-declaration redeclarations, and conflict diagnostics.

### Scope management

`begin_scope` allocates or reuses `cp_binding_level`, initializes it based on `scope_kind`, and pushes it with `push_binding_level`. `leave_scope` pops the level, caches top-level class levels in `previous_class_level`, frees non-namespace levels, and recomputes `class_binding_level` when leaving classes.

Class scope push/pop uses `pushlevel_class` and `poplevel_class`. Class pop restores `REAL_IDENTIFIER_TYPE_VALUE` entries from `type_shadowed`, removes identifier bindings from `class_shadowed`, frees class binding records, and leaves the scope.

Nested namespace/class entry helpers (`push_scope`, `push_inner_scope`, `push_nested_namespace`) temporarily adjust `current_namespace`, `current_binding_level`, template parameter scopes, and class stacks so callers can perform lookup or insertion in non-current scopes.

### Using declarations and directives

`lookup_using_decl` accepts namespace, enum, and class scopes. It validates C++20 enum using-declarations, inheriting constructors, dependent scopes, non-base/unrelated enum cases, destructor misuse, namespace misuse, and ambiguity. It returns a `USING_DECL` carrying scope, target declarations, dependency, context, and unrelated enum flags.

`do_nonmember_using_decl` merges namespace/block using-declarations into value/type bindings. It checks function signature conflicts, existing using entries, anticipated builtins, module purview/export flags, and creates explicit `USING_DECL` wrappers when module reveal/export metadata must be attached.

`finish_nonmember_using_decl` performs lookup, emits debug info, merges namespace-scope current/imported bindings, or records a local `USING_STMT` plus local bindings. `finish_using_directive` records using-directives, emits debug info for namespace scope, and diagnoses unsupported `strong`, OpenMP attributes, annotations, and ignored attributes.

### Diagnostics and suggestions

`check_local_shadow` implements local shadowing errors and warnings for parameters, captures, condition/for/catch scopes, class members, globals, and `-Wshadow` variants. It suppresses warnings for generated or name-independent cases and avoids expensive module lazy-loading cascades for clones/instantiations/defaulted functions/regenerated lambdas.

Name suggestion helpers search other namespaces and scoped enums, known missing standard headers, built-in defines requiring options, macros, visible bindings, class fields, and keywords. Deferred diagnostics (`namespace_limit_reached`, `show_candidate_location`, `suggest_alternatives`, `missing_std_header`, `macro_use_before_def`) postpone notes until after the primary diagnostic.

## State Mutated

- Global/current parser state: `current_binding_level`, `class_binding_level`, `previous_class_level`, `current_namespace`, `current_function_decl`, `current_lang_base`, `current_lang_name`, `cp_unevaluated_operand`, `c_inhibit_evaluation_warnings`, `suppress_location_wrappers`, and `scope_chain`.
- Identifier state: `IDENTIFIER_BINDING`, `REAL_IDENTIFIER_TYPE_VALUE`, `IDENTIFIER_MARKED`, and lookup marker bits `LOOKUP_SEEN_P`/`LOOKUP_FOUND_P`.
- Namespace state: `DECL_NAMESPACE_BINDINGS`, `NAMESPACE_LEVEL(ns)->names`, `NAMESPACE_LEVEL(ns)->using_directives`, `DECL_NAMESPACE_INLINEES`, namespace module purview/export/import flags, source locations, and binding-vector duplicate/internal-decl maps.
- Class state: `CLASSTYPE_MEMBER_VEC`, `TYPE_FIELDS`, `class_shadowed`, `type_shadowed`, `CLASSTYPE_NON_AGGREGATE`, lazy special-member flags, class template declaration lists, and inherited-binding flags.
- Declaration state: `DECL_CONTEXT`, `TREE_PUBLIC`, module attachment/export/purview/import flags, local extern aliases, assembler names for extern "C", TLS model, visibility, local discriminators, and debug emission.
- Allocation/reuse pools: `free_bindings`, `free_binding_level`, and `free_saved_scope`.
- Diagnostic-related static state: binding oracle lookup cache in `query_oracle`, fuzzy lookup vectors, `extern_c_decls`, and warning suppression on declarations.

## Dependencies

- GCC C++ front-end tree and binding infrastructure from `cp-tree.h`, including `tree`, `cp_binding_level`, `cxx_binding`, overload iterators, `LOOK_want`, `LOOK_where`, `TAG_how`, `scope_kind`, and many declaration/type predicates.
- GCC module support: `modules_p`, `module_has_cmi_p`, `module_maybe_has_cmi_p`, `module_purview_p`, `module_exporting_p`, `named_module_purview_p`, `header_module_p`, `get_import_bitmap`, `lazy_load_binding`, `lazy_load_pendings`, `visible_instantiation_path`, `visible_from_instantiation_origination`, `get_originating_module`, `set_originating_module`, `check_module_decl_linkage`, and module binding-vector macros.
- Overload and lookup helpers: `ovl_make`, `ovl_insert`, `lookup_add`, `lookup_maybe_add`, `lookup_mark`, `ovl_skip_hidden`, `OVL_*` macros, `lkp_iterator`, `ovl_iterator`, `lookup_member`, `lookup_fnfields`, `lookup_member_fuzzy`, `BASELINK_*`, and `MAYBE_BASELINK_FUNCTIONS`.
- Type/declaration semantic helpers: `duplicate_decls`, `decls_match`, `same_type_p`, `complete_type`, `dependent_type_p`, `uses_template_parms`, `processing_template_decl`, `push_template_decl`, `finish_member_declaration`, `check_template_shadow`, `determine_visibility`, and local typedef/incomplete-var registration.
- Diagnostics: `error`, `error_at`, `pedwarn`, `permerror`, `warning`, `warning_at`, `inform`, `auto_diagnostic_group`, `gcc_rich_location`, deferred diagnostics, option IDs, and spellcheck helpers.
- Preprocessor/macro and known-header facilities: `cpp_lookup`, `cpp_fun_like_macro_p`, `best_macro_match`, `cpp_macro_definition_location`, `get_cp_stdlib_header_for_name`, `get_option_for_builtin_define`, and generated `std-name-hint.h`.
- Debug hooks: `debug_hooks->imported_module_or_decl`, `debug_hooks->early_global_decl`, and statement debug wrappers via `USING_STMT`.
- Garbage-collected allocation and vectors: `ggc_alloc`, `ggc_cleared_alloc`, `ggc_free`, `vec_safe_*`, `auto_vec`, `hash_table<named_decl_hash>`, `hash_set`, `hash_map`, and bitmap APIs.

## Risks and Invariants

- Lookup marking is global tree-node state. `name_lookup::preserve_state` and `restore_state` must exactly unmark/remark interrupted lookups, especially recursive ADL during template instantiation.
- `BINDING_VECTOR` cluster ordering and spans are assumed sorted. `search_imported_binding_slot`, `append_imported_binding_slot`, lazy loading, and imported namespace span extension rely on this ordering and on fixed slots fitting in the first cluster.
- Stat-hack encoding is pervasive. Callers must use `MAYBE_STAT_DECL`, `MAYBE_STAT_TYPE`, visibility flags, and hidden flags correctly or they can expose hidden friends/builtins, lose type bindings, or mis-handle `struct stat`-style type/value coexistence.
- Module visibility is complex and partly approximate. The chunk contains FIXMEs around instantiation-point visibility, partition mergeability, constant-evaluation visibility, global-module class merging, and imported namespace visibility handling.
- Class member vector correctness depends on sorting by identifier pointer, stable UID fallback, conversion-operator marker conventions, and dedup rules. Mistakes affect binary search and can make member lookup miss declarations.
- Lazy member/module loading can cause cascading side effects during lookup. Several paths deliberately avoid loading lazy module slots for fuzzy suggestions or tentative module reachability.
- Local extern aliasing copies declarations into namespace scope and strips function default arguments. Incorrect context/type reconstruction can corrupt linkage or later overload matching.
- Shadow diagnostics are sensitive to parser state and generated declarations. The code suppresses or changes behavior for lambdas, defaulted functions, clones, instantiations, artificial scopes, name-independent declarations, and local classes.
- Namespace creation/reuse across modules must preserve public namespace identity while keeping anonymous/header-unit namespaces distinct. `push_namespace`, `reuse_namespace`, `make_namespace_finish`, and `add_imported_namespace` share this invariant.
- The chunk ends inside `push_to_top_level`; top-level save/restore correctness cannot be fully evaluated from this chunk alone.

## Unresolved Cross-Chunk References

- `push_to_top_level` starts at lines 8995-9019 but its body continues after this chunk. The save of current bindings, function context, language/evaluation flags, class stack, and corresponding restore in `pop_from_top_level` are cross-chunk continuation points.
- Later definitions after line 9019 provide `pop_from_top_level`, `maybe_push_to_top_level`, `maybe_pop_from_top_level`, namespace push/pop helpers, imported namespace creation, `pop_everything`, `cp_emit_debug_info_for_using`, and `dependent_local_decl_p`; only their earlier callers or partial setup are visible here.
- Binding-vector creation/appending support is partly visible before line 411 but depends on macros/types and module loader functions declared elsewhere. The exact layout contract for `binding_cluster`, `binding_slot`, and `BINDING_VECTOR_*` is external.
- Many semantic checks (`duplicate_decls`, `decls_match`, `lookup_member`, `push_template_decl`, `finish_member_declaration`, `check_template_shadow`, `determine_visibility`, module visibility helpers) are called but defined in other GCC front-end files.
- The generated `std-name-hint.h` is included in this chunk but not researched here as a separate generated artifact.


### chunk_f0d368dcd699_0002 lines 9020-9835

# Chunk Research: chunk_f0d368dcd699_0002

Source path: `sources/gcc/gcc/cp/name-lookup.cc`  
Line range: 9020-9835

## Scope Notes

This chunk covers the tail of `push_to_top_level`, all of `pop_from_top_level`, helper state for `maybe_push_to_top_level`, namespace entry/exit helpers, using-directive registration, top-level declaration helpers, namespace creation/reuse/import logic, syntax-error scope cleanup, debug-info emission for using declarations, and `dependent_local_decl_p`. It ends at the generated GC include `gt-cp-name-lookup.h`.

The range starts inside `push_to_top_level`; allocation/reuse of `saved_scope` and the start of the binding-store helpers are in the preceding lines.

## APIs

- `push_to_top_level()`: temporarily makes lookup behave as if the current scope is the global namespace. In this visible tail it saves function/class/local binding state, clears local `IDENTIFIER_BINDING` state, resets language/evaluation warning globals, switches `current_namespace` to `global_namespace`, and pushes an empty class stack frame.
- `pop_from_top_level()`: restores the saved `scope_chain`, identifier bindings, type values, function context, evaluation-warning flags, and returns the `saved_scope` object to `free_saved_scope` for reuse.
- `maybe_push_to_top_level(tree d)` / `maybe_pop_from_top_level(bool)`: conditionally use full top-level switching unless `d` is function-local. The function-local path only saves/restores selected evaluation globals and optional `cfun` context through `local_state_stack`.
- `push_nested_namespace(tree ns)` / `pop_nested_namespace(tree ns)`: recursively enter and leave a namespace chain rooted at `global_namespace`, using `resume_scope`, `leave_scope`, and top-level push/pop.
- `add_imported_using_namespace(tree ns, tree target)`: public wrapper used by module import code to add an imported using-directive to a namespace's `using_directives`.
- `finish_using_directive(tree target, tree attribs)`: parser-facing completion for a `using namespace` directive, including statement/debug emission, using-directive storage, and attribute diagnostics.
- `pushdecl_top_level(tree x)` and `pushdecl_top_level_and_finish(tree x, tree init)`: install declarations in the global namespace, with the second helper also calling `cp_finish_decl`.
- `push_namespace(tree name, bool make_inline)` / `pop_namespace()`: enter or create namespace scopes, handling inline namespace reopening, namespace aliases, modules, export diagnostics, and binding-level resumption.
- `expose_existing_namespace(tree ns)`: for modules, ensure a reachable namespace is present in the current translation unit's binding slot and mark it purview-visible when needed.
- `add_imported_namespace(tree ctx, tree name, location_t loc, unsigned import, bool inline_p, bool visible_p)`: module import hook that finds or creates an imported namespace and appends or extends an imported binding slot.
- `pop_everything()`: error-recovery helper that unwinds non-namespace binding levels, using `pop_nested_class` for class scopes and `poplevel` otherwise.
- `cp_emit_debug_info_for_using(tree t, tree context)`: emits debug info or statement-list entries for using declarations/directives, iterating overload sets and suppressing templates/builtins.
- `dependent_local_decl_p(tree d)`: tests whether a local declaration belongs to a dependent scope by walking from the identifier binding scope to the nearest `this_entity` and checking `uses_template_parms`.

Static helpers in this range are `add_using_namespace`, `emit_debug_info_using_namespace`, `push_inline_namespaces`, `reuse_namespace`, `make_namespace`, and `make_namespace_finish`.

## Control Flow

`push_to_top_level` starts this chunk by choosing the binding-level walk root from `scope_chain ? current_binding_level : 0`. If `cfun` is active, it calls `push_function_context` and records that `pop_from_top_level` must reverse it. It saves class-shadowed bindings from `previous_class_level`, then walks outward through binding levels until a namespace level is reached. For non-namespace levels it stores ordinary names, stores class-shadowed type bindings for class levels, and restores identifier type values from `type_shadowed`. Once a namespace is encountered, it jumps directly to the global namespace level, records saved state in `saved_scope`, clears evaluation flags, resets current function/namespace/language globals, and pushes a fresh class stack.

`pop_from_top_level` is the inverse path. It pops the temporary class stack, releases `current_lang_base`, restores `scope_chain`, replays all saved `IDENTIFIER_BINDING` and real type-value slots, pops the saved function context if needed, restores evaluation flags and `current_function_decl`, then chains the `saved_scope` into `free_saved_scope`.

`maybe_push_to_top_level` computes `push_to_top` from lambda status, lambda type declarations, absence of `current_function_decl`, or lack of `decl_function_context(d)`. Full push/pop is used for those cases. Function-local non-template cases avoid changing lookup scopes and only save/clear `cp_unevaluated_operand`, `c_inhibit_evaluation_warnings`, `cp_noexcept_operand`, and function context.

Namespace traversal helpers are stack-like. `push_nested_namespace` recurses to the parent until `global_namespace`, does `push_to_top_level` there, then resumes each namespace level on unwind. `pop_nested_namespace` walks parent contexts back to global, updating `current_namespace` and calling `leave_scope`, then restores the previous top-level state.

Using-directive control flow deduplicates by comparing `USING_DECL_DECLS` against the target namespace. If no existing using decl is present, it builds a `USING_DECL`; if modules are enabled it updates purview/export/import flags before appending it. `finish_using_directive` emits either a statement for non-namespace scope or debug info for namespace scope, adds the directive, then diagnoses attributes: deprecated `strong`, OpenMP attributes not allowed in this context, annotations, and ignored attributes.

Namespace creation/reopening in `push_namespace` first performs qualified lookup in `current_namespace` without using-directives. Ambiguous lookup results are filtered to namespace declarations; multiple remaining namespaces trigger a diagnostic but one is selected, preferring the shallower/equal-depth candidate according to `SCOPE_DEPTH`. Namespace aliases are rejected unless their target is nested acceptably under the current namespace, in which case GCC diagnoses and uses the target. Existing namespaces may need module exposure along their context chain and inline parent namespaces are pushed before entering the selected namespace.

If lookup found no namespace, `push_namespace` searches the current namespace binding slot and may reuse a module-shared namespace. Otherwise it builds a new `NAMESPACE_DECL`, pushes it, adds it to the namespace binding level, refreshes the binding slot because `pushdecl` may rehash, and finishes the namespace by allocating a `cp_binding_level`, wiring `NAMESPACE_LEVEL`, registering inline namespaces, emitting implicit debug info, and adding the implicit using-directive for unnamed namespaces. After creation or reuse, export and purview flags are applied, invalid exports of internal/unnamed namespaces are diagnosed, late `inline namespace` redeclarations are rejected, and the namespace scope is resumed.

`add_imported_namespace` follows the same create-or-reuse helpers for module import. For public namespaces with a binding vector, it attempts to extend the final imported slot when visibility, namespace declaration, and contiguous import index match; otherwise it appends a new imported binding slot and stores either the namespace decl or a `stat_hack` wrapper for invisible imports.

The final utilities are short: `pop_everything` unwinds until namespace scope; `cp_emit_debug_info_for_using` normalizes baselinks, iterates lookup results, skips unsupported templates and external builtins, and emits either `USING_STMT` nodes or debug-hook imports; `dependent_local_decl_p` walks binding levels to associate a local declaration with a dependent template scope.

## State Mutations

Major global or shared state changed in this range includes:

- Scope state: `scope_chain`, `current_binding_level` indirectly via `resume_scope`/`leave_scope`, `current_namespace`, class stack state through `push_class_stack`/`pop_class_stack`, and function context through `push_function_context`/`pop_function_context`.
- Saved-scope state: `saved_scope::prev`, `bindings`, `old_bindings`, `need_pop_function_context`, `function_decl`, `unevaluated_operand`, `inhibit_evaluation_warnings`, `suppress_location_wrappers`, and `free_saved_scope`.
- Identifier lookup state: `IDENTIFIER_BINDING`, `IDENTIFIER_MARKED`, and `IDENTIFIER_TYPE_VALUE`/real type values for identifiers saved from local, class, and type-shadowed binding lists.
- Evaluation/global parser state: `current_function_decl`, `current_lang_base`, `current_lang_name`, `cp_unevaluated_operand`, `c_inhibit_evaluation_warnings`, `suppress_location_wrappers`, and `cp_noexcept_operand` in the local-state path.
- Namespace binding state: `NAMESPACE_LEVEL`, `DECL_NAMESPACE_BINDINGS` slots through `find_namespace_slot`, binding vectors and imported slots through `get_fixed_binding_slot`/`append_imported_binding_slot`, `DECL_NAMESPACE_INLINEES`, namespace `using_directives`, and `NAMESPACE_LEVEL(...)->names`.
- Declaration/module flags: `DECL_CONTEXT`, `TREE_PUBLIC`, `DECL_SOURCE_LOCATION`, `DECL_NAMESPACE_INLINE_P`, `DECL_MODULE_IMPORT_P`, `DECL_MODULE_PURVIEW_P`, and `DECL_MODULE_EXPORT_P`.
- Debug/statement side effects: calls into `debug_hooks->imported_module_or_decl`, creation of `USING_STMT` nodes via `add_stmt`, and warnings/errors/informs emitted for attributes, namespace ambiguity, invalid inline/export usage, and imported inline mismatches.

## Dependencies

This chunk depends on binding and lookup helpers defined earlier in the file: `store_bindings`, `store_class_bindings`, `store_binding_p`, `find_namespace_slot`, `get_fixed_binding_slot`, `append_imported_binding_slot`, `stat_hack`, `resume_scope`, `leave_scope`, `pushdecl`, `pushdecl_namespace_level`, `add_decl_to_level`, `namespace_bindings_p`, and `name_lookup::search_qualified`.

It also depends on GCC C++ front-end data structures and macros from headers such as `cp-tree.h` and earlier file sections: `tree`, `cp_binding_level`, `cxx_saved_binding`, `cp_class_binding`, `binding_cluster`, `binding_slot`, `saved_scope`, `NAMESPACE_DECL`, `TREE_LIST`, `FUNCTION_DECL`, `TEMPLATE_DECL`, `TYPE_DECL`, `OVERLOAD`, `DECL_NAMESPACE_ALIAS`, `CP_DECL_CONTEXT`, `FROB_CONTEXT`, `SCOPE_DEPTH`, `NAMESPACE_LEVEL`, `DECL_NAMESPACE_INLINEES`, `BINDING_VECTOR_*`, `STAT_HACK_P`, `MAYBE_STAT_DECL`, `MAYBE_BASELINK_FUNCTIONS`, `LAMBDA_FUNCTION_P`, and `LAMBDA_TYPE_P`.

External subsystem dependencies include template/dependency checks (`uses_template_parms`, `processing_template_decl`), function context state (`cfun`, `push_function_context`, `pop_function_context`), declaration finishing (`cp_finish_decl`), module state (`modules_p`, `module_purview_p`, `module_exporting_p`, `header_module_p`), parser/statement state (`building_stmt_list_p`, `build_stmt`, `add_stmt`, `input_location`), diagnostics (`error`, `error_at`, `warning`, `inform`, `auto_diagnostic_group`, `print_candidates`), attributes (`get_attribute_name`, `get_attribute_namespace`, `attribute_ignored_p`, `annotation_p`, OpenMP identifiers/flags), and debug hooks.

Known callers visible by repository search include parser namespace handling and using directives, module import namespace reconstruction, friend/template declaration insertion, built-in/ABI declaration setup, RTTI guard declarations, constraints/template instantiation, optimizer and reflection top-level transitions, and semantic error recovery.

## Risks And Edge Cases

- The chunk begins after `push_to_top_level` has selected or allocated `saved_scope`; correctness of vector reuse, zeroing, and `old_bindings` reservation belongs to the preceding chunk.
- `push_to_top_level` must restore every local/class identifier binding it clears. Any missing `store_bindings` source list or missed `class_shadowed` entry could expose or hide names incorrectly during template instantiation.
- The binding-level walk intentionally stops at namespace scopes because namespace scopes do not affect `IDENTIFIER_BINDING`; this relies on namespace bindings being looked up through namespace binding tables rather than identifier local-binding chains.
- `maybe_push_to_top_level` has a split restoration protocol. Callers must pass the exact returned boolean to `maybe_pop_from_top_level`; otherwise `scope_chain` or `local_state_stack` will become unbalanced.
- The function-local path asserts `!processing_template_decl`, so callers using it during template processing would fail checking builds.
- `push_nested_namespace` is recursive and assumes namespace parent chains eventually reach `global_namespace`; malformed namespace contexts would recurse or unwind incorrectly.
- `add_using_namespace` deduplicates only by `USING_DECL_DECLS(target)`. Existing using declarations have their module flags updated, so a previously imported directive can become non-imported when a non-imported declaration is seen.
- `finish_using_directive` emits debug info before processing attributes; invalid attributes still leave the using-directive recorded.
- Namespace ambiguity filtering mutates `lookup.value` by stitching non-namespace candidates out of a `TREE_LIST`. Downstream diagnostics rely on the remaining list still representing candidates accurately.
- Namespace alias fallback accepts some invalid syntax after a diagnostic when the alias target is nested under the current namespace. This is intentionally permissive but can obscure later behavior if callers expect hard rejection.
- `push_namespace` refreshes namespace binding slots after `pushdecl` because hash-table growth can invalidate pointers; missing a refresh in similar code would be unsafe.
- Module binding-vector manipulation in `expose_existing_namespace` and `add_imported_namespace` assumes fixed slot and cluster invariants. The visible FIXME explicitly says `visible_p` handling is not fully correct, especially around GLOBAL/PARTITION/CURRENT slot insertion.
- `add_imported_namespace` compresses contiguous imported slots only when visibility, declaration, base/span, and cluster-position conditions align; non-contiguous imports or fixed-slot-only vectors force additional slots.
- `cp_emit_debug_info_for_using` silently skips `TEMPLATE_DECL` with a FIXME, so debug info for using declarations involving templates is incomplete in this chunk.
- `dependent_local_decl_p` assumes `IDENTIFIER_BINDING(DECL_NAME(d))` exists and belongs to the current lookup result, as stated in the comment; using it outside that precondition risks null or stale binding traversal.

## Unresolved Cross-Chunk References

- Lines before 9020 define the start of `push_to_top_level`, `saved_scope` allocation/reuse, `scope_chain`, `free_saved_scope`, and the binding-store helpers this chunk relies on.
- Earlier file sections define binding-vector layout and fixed/imported slot helpers used by namespace import/reuse logic; those details are only consumed here.
- The semantics of `name_lookup::search_qualified`, overload iteration, `strip_using_decl`, current-module visibility, and namespace binding table updates are implemented in earlier chunks and determine how `push_namespace` and imported namespaces behave.
- Parser code outside this chunk determines when `finish_using_directive`, `push_namespace`, `pop_namespace`, and nested namespace push/pop are paired and how many namespace scopes are expected to be popped.
- Module import code outside this chunk supplies `import` indices and `visible_p` to `add_imported_namespace`; the visible FIXME requires cross-checking later module merge/lookup behavior.
- `gt-cp-name-lookup.h` is generated after this chunk and supplies GC metadata for structures and globals referenced in this file; the generated content is not visible in the chunk.


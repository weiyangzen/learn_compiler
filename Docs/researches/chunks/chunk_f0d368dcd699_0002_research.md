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

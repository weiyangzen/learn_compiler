# Research: sources/gcc/gcc/cp/name-lookup.h

## Purpose
`name-lookup.h` declares the core data structures, flags, macros, enums, and entrypoints for GCC C++ front-end name binding and scope management. It defines how identifiers map to value/type bindings across block, class, namespace, and module-aware lookup contexts, and it exposes the public interface used by parser, declaration, and module code to push scopes, install declarations, and perform qualified or unqualified lookup.

## Important APIs/data structures
- `cxx_binding`: per-identifier binding node linking a `value`, `type`, owning `scope`, and status bits such as `value_is_inherited`, `is_local`, and `type_is_hidden`.
- `cxx_saved_binding`: temporary snapshot used when bindings must be saved and restored during implicit instantiation or similar deferred processing.
- `binding_slot`, `binding_index`, `binding_cluster`, `tree_binding_vec`: compact module-binding storage for lazy-loaded and imported declarations. `binding_slot` can encode either a real `tree` binding or a lazily loaded module section number in pointer low bits.
- `cp_class_binding`: pairs an identifier with its `cxx_binding *` for class-shadow tracking.
- `cp_binding_level`: the main scope object. It tracks declared names, `using` directives, shadowed class/type bindings, nested `BLOCK`s, owning entity, parent scope, cleanup statement list, scope depth, `scope_kind`, and multiple scope-state flags.
- Scope predicates/macros: `LOCAL_BINDING_P`, `INHERITED_VALUE_BINDING_P`, `HIDDEN_TYPE_BINDING_P`, `STAT_HACK_P`, `global_scope_p`, `current_binding_level`, `class_binding_level`, plus module-binding flag macros such as `BINDING_VECTOR_GLOBAL_DUPS_P` and `MODULE_BINDING_PARTITION_P`.
- Scope enums:
  - `scope_kind`: classifies binding contours such as `sk_block`, `sk_class`, `sk_namespace`, `sk_template_parms`, `sk_lambda`, `sk_contract`, and cleanup/control-flow-specific scopes.
  - `LOOK_where`: bitmask-like enum class selecting lookup domains (`BLOCK`, `CLASS`, `NAMESPACE`).
  - `LOOK_want`: bitmask-like enum class selecting desired entity categories and visibility extensions (`TYPE`, `NAMESPACE`, `HIDDEN_FRIEND`, `HIDDEN_LAMBDA`, `ANY_REACHABLE`).
  - `TAG_how`: policy for elaborated-type/tag lookup and insertion (`CURRENT_ONLY`, `GLOBAL`, `INNERMOST_NON_CLASS`, `HIDDEN_FRIEND`).
  - `WMB_Flags`: annotations returned while walking module bindings, including duplicates, export, using, hidden, and purview state.
- Key lookup and scope APIs:
  - Scope stack management: `begin_scope`, `leave_scope`, `push_scope`, `pop_scope`, `push_inner_scope`, `pop_inner_scope`, `push_binding_level`, `push_to_top_level`, `pop_from_top_level`.
  - Query helpers: `global_bindings_p`, `namespace_bindings_p`, `local_bindings_p`, `template_parm_scope_p`, `innermost_scope_kind`, `function_parm_depth`.
  - Name lookup: `lookup_name`, `lookup_qualified_name`, `lookup_elaborated_type`, `get_namespace_binding`, `get_global_binding`, `get_class_binding`, `lookup_class_binding`, `lookup_arg_dependent`.
  - Declaration installation: `pushdecl`, `pushdecl_class_level`, `pushdecl_namespace_level`, `pushdecl_top_level`, `pushdecl_outermost_localscope`, `pushtag`, `set_global_binding`.
  - Namespace/class helpers: `do_namespace_alias`, `do_class_using_decl`, `finish_nonmember_using_decl`, `finish_using_directive`, `push_namespace`, `pop_namespace`, `push_nested_namespace`, `pop_nested_namespace`.
  - Module integration: `import_module_binding`, `set_module_binding`, `walk_module_binding`, `add_imported_namespace`, `add_module_namespace_decl`, `mergeable_namespace_slots`, `add_mergeable_namespace_entity`.

## Control flow
1. Parsing and declaration code enter scopes with `begin_scope`/`push_scope`, causing `current_binding_level` to move to a fresh or reused `cp_binding_level`.
2. New declarations are inserted through `pushdecl*` or `pushtag`, which update value/type bindings, namespace/class/member slots, and possibly shadow-tracking structures.
3. Lookup callers choose search breadth with `LOOK_where` and entity preferences/visibility extensions with `LOOK_want`; `lookup_name` or `lookup_qualified_name` then traverse block, class, namespace, and optionally module-provided bindings.
4. Class and namespace-specific operations use direct binding tables (`get_class_binding*`, member slots, namespace slots) rather than purely linear scope walking.
5. Module-aware lookups may consult `tree_binding_vec` storage, import lazy bindings, and iterate imported declarations with `walk_module_binding`, preserving provenance flags such as duplicate, exported, or hidden status.
6. On scope exit, `leave_scope`, `pop_scope`, or `pop_bindings_and_leave_scope` restore prior bindings, emit `BLOCK` trees if needed, and preserve any cleanup statements or shadowed type state.

## Dependencies
- Includes `c-family/c-common.h`, so it depends on the C-family front-end’s shared declarations and the `tree` representation used throughout GCC.
- Uses GCC garbage-collected data annotations (`GTY`) and front-end containers such as `vec<..., va_gc>`.
- Depends on GCC tree and overload infrastructure macros/types such as `TREE_CODE`, `OVERLOAD_CHECK`, `OVL_FUNCTION`, `TREE_TYPE`, `BINDING_VECTOR_CHECK`, and namespace/class tree nodes declared elsewhere in the C++ front end.
- Module support relies on `hash_map` and `simple_hashmap_traits` via `module_tree_map_t`, plus bitmap-based partition walking in `walk_module_binding`.

## Integration points
- Parser and semantic analysis code use these declarations to maintain scope during parsing of classes, namespaces, templates, lambdas, requires-expressions, and contract assertions.
- Declaration handling in files such as `decl.cc` and class/namespace processing code use `pushdecl*`, binding-level structures, and shadow-state helpers to implement C++ name hiding and redeclaration rules.
- Argument-dependent lookup and `using` processing integrate through `lookup_arg_dependent`, `finish_using_directive`, `push_using_decl_bindings`, and namespace import helpers.
- C++20 modules support plugs into the same lookup layer through `tree_binding_vec`, lazy binding slots, imported namespace functions, and provenance-aware module binding walkers.
- Debug-info generation ties in via `cp_emit_debug_info_for_using`.

## Risks
- The header encodes many invariants in bit flags and tree-layout overlays; incorrect use of fields like `base.u.dependence_info.*` or overloaded flag bits can corrupt unrelated tree metadata.
- Lazy module binding encoding stores state in pointer low bits, so misuse or assumptions about alignment could cause hard-to-debug failures.
- Name lookup semantics are split across block/class/namespace/module paths, increasing risk of subtle regressions in hidden friend lookup, type hiding, or reachable-but-not-visible module declarations.
- Several macros expose raw structural access rather than type-safe helpers, so callers can bypass invariants around stat hacks, hidden bindings, or duplicate module entities.
- `cp_binding_level` carries both persistent scope data and transient state such as `defining_class_p`; reusing levels incorrectly could leak state between semantic phases.

## Test/build signals
- This header is central to the GCC C++ front end; breakage would surface broadly in parsing, template lookup, namespace handling, and module tests.
- Presence of dedicated module-binding APIs and contract/lambda/requires scope kinds signals coverage expectations in newer language-feature test suites.
- Debug-only assertions in helper methods such as `binding_slot::get_lazy`/`set_lazy` indicate internal checking builds are expected to validate encoding invariants.


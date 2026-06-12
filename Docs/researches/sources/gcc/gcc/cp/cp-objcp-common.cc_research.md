# Research: sources/gcc/gcc/cp/cp-objcp-common.cc

## Purpose

`cp-objcp-common.cc` implements language hooks and helper routines shared by the C++ and ObjC++ frontends. It centralizes common feature registration, tree-node sizing/typing, debug-info attribute decisions, builtin detection, dump registration, option handling, and several semantic utility hooks that the shared GCC infrastructure expects.

## Important APIs/Data Structures

- `cp_register_features()`: registers C++ feature names for `__has_feature` / `__has_extension`.
- `cxx_get_alias_set(tree t)`: C++ alias-set hook with special handling for fake base types.
- `cp_tree_size(enum tree_code code)`: size callback for C++/ObjC++-specific tree nodes.
- `cp_var_mod_type_p(tree type, tree fn)`: identifies pointer-to-member variable-length cases not handled by generic logic.
- `cp_get_debug_type(const_tree type)`: maps certain frontend types to debug-info-friendly substitutes and caches them in `debug_type_map`.
- `cp_decl_dwarf_attribute(const_tree decl, int attr)` and `cp_type_dwarf_attribute(const_tree type, int attr)`: selective DWARF attribute emission.
- `cp_unit_size_without_reusable_padding(tree type)` and `cp_classtype_as_base(const_tree field)`: size/layout hooks for classes and base subobjects.
- `cp_get_global_decls()` and `cp_pushdecl(tree decl)`: namespace-scope integration hooks.
- `names_builtin_p(const char *name)`: answers the C-family builtin query for C++ names, traits, and selected reserved identifiers.
- `cp_register_dumps(gcc::dump_manager *dumps)`: registers C++-specific dump streams.
- `cp_common_init_ts()`: marks C++/ObjC++ tree codes with the correct tree-structure tags for GC/type handling.
- `cp_handle_option(...)`: handles module-specific options before delegating to common C-family option processing.
- `cp_feature_selector` and `cp_feature_info`: compact data-driven representation for feature availability by dialect or enabling flag.
- `cp_feature_table[]`: static registry backing `cp_register_features()`.

## Control Flow

The file is mostly a set of hook implementations rather than one linear pass.

- Feature detection is table-driven. `cp_register_features()` iterates `cp_feature_table`, uses `cp_feature_selector::has_feature()` to classify each feature as unavailable/extension/feature, and registers the visible ones with `c_common_register_feature`.
- Tree-node support is split between:
  - `cp_tree_size()`, which maps C++-specific tree codes to exact allocation sizes or falls back by tree-code class;
  - `cp_common_init_ts()`, which classifies those tree codes into GCC's tree-structure families.
- Debug-info support flows through `cp_get_debug_type`, `cp_decl_dwarf_attribute`, and `cp_type_dwarf_attribute`, which inspect frontend-specific type/decl properties and only emit attributes when a precise C++ semantic property is present.
- Namespace and builtin utilities (`cp_get_global_decls`, `cp_pushdecl`, `identifier_global_value`, `identifier_global_tag`, `names_builtin_p`) provide narrow service hooks to shared C-family code.
- `cp_register_dumps()` allocates dump identifiers for class/module/raw/coroutine/template-instantiation streams.
- `cp_handle_option()` first tries `handle_module_option`; if that declines the option, it falls through to `c_common_handle_option`.

## Dependencies

- Depends on `cp-tree.h` and the C++ frontend tree/declaration model.
- Uses shared C-family support from `c-family/c-common.h`.
- Pulls DWARF attribute constants from `dwarf2.h`.
- Uses `stringpool.h` for identifier handling.
- Relies on GCC dump management, option parsing, alias analysis, and module-option helpers exposed through included frontend/backend headers.

## Integration Points

- This file provides many of the implementations named by macros in `cp-objcp-common.h`, so it is the runtime half of the shared C++/ObjC++ langhook layer.
- `c_family_register_lang_features()` in `cp-lang.cc` delegates feature registration here.
- Generic GCC code queries it for:
  - tree sizing and typing;
  - alias sets;
  - variably modified types;
  - builtin-name detection;
  - namespace-scope declaration access;
  - DWARF metadata;
  - option handling;
  - debug dump registration.
- The debug-type cache stabilizes debug-info output across garbage-collection points, which is a subtle but important contract with the debug emitter.

## Risks

- `cp_tree_size()` and `cp_common_init_ts()` must remain synchronized with the set of C++ tree codes; drift here can cause GC corruption, wrong allocation sizes, or backend crashes.
- Feature registration is table-driven and easy to extend, but mistakes in dialect thresholds or flag wiring directly affect user-visible `__has_feature`/`__has_extension` behavior.
- Debug-info hooks encode precise language semantics like `explicit`, `deleted`, `defaulted`, reference qualification, inline namespaces, and anonymous aggregates. Under-reporting loses information; over-reporting creates incorrect DWARF.
- `names_builtin_p()` mixes true builtins, traits, and reserved C++ keywords with versioned return values for some operators; callers must correctly interpret non-boolean results like `201802L`.
- `cp_handle_option()` gives modules first refusal on options, so ordering changes can subtly alter command-line semantics.

## Test/Build Signals

- The file is full of langhook-style integration points, so regressions usually surface in broad frontend behavior rather than isolated unit failures.
- Feature-table coverage should include dialect-gated compilation tests for `__has_feature` and `__has_extension`.
- DWARF attribute hooks imply debug-info tests around deleted/defaulted/constexpr/ref-qualified functions, inline variables, inline namespaces, and anonymous aggregates.
- `cp_common_init_ts()`/`cp_tree_size()` are structural enough that failures often show up as GC or tree-walking crashes during ordinary compiler test runs.
- Dump registration provides explicit signal names (`.class`, `.module`, `.raw`, `.coro`, `.tinst`) that can be validated by dump-producing tests.

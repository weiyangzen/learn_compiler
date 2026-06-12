# Research: sources/gcc/gcc/rust/util/rust-hir-map.cc

## Purpose
This file implements the Rust frontend’s central analysis registry for cross-linking crates, AST nodes, HIR nodes, definitions, paths, modules, macros, procedural macros, lang items, visibility, captures, and several other compiler facts.

## Important APIs/data structures
- `Analysis::NodeMapping` packages `{CrateNum, NodeId, HirId, LocalDefId}` and can derive a `DefId`.
- `Analysis::Mappings` is a process-global singleton accessed with `Mappings::get()`.
- Core maps include:
  - crate registries: `crate_names`, `crate_node_to_crate_num`, AST/HIR crate maps
  - def registries: `defIdMappings`, `defIdTraitItemMappings`, `localDefIdMappings`
  - HIR registries for items, enums, traits, extern blocks/items, impls/items, modules, exprs, types, stmts, params, patterns, path segments
  - node/HIR bidirectional maps, location map, canonical paths, visibility, module children, AST items
  - macro maps for `macro_rules!`, exported macros, and procedural macro definitions/invocations
  - lang-item, auto-trait, capture, derived-node, and function-node sets/maps.

## Control flow
- Construction seeds ID iterators and creates a synthetic `builtinMarker` `HIR::ImplBlock` used as a placeholder marker impl.
- Crate registration flows through `get_next_crate_num`, `set_current_crate`, `insert_ast_crate`, and `insert_hir_crate`, with node/HIR back-links installed as crates are inserted.
- ID allocation is stateful:
  - `get_next_node_id()` increments a global iterator and fatally errors on exhaustion.
  - `get_next_hir_id(crate)` allocates globally but also records per-crate membership in `hirNodesWithinCrate`.
  - `get_next_localdef_id(crate)` allocates within a per-crate counter map.
- Most insert/lookup pairs follow a uniform pattern: assert absence on insert, store in the relevant map, then wire `NodeId -> HirId` and sometimes source locations.
- Iteration helpers (`iterate_impl_items`, `iterate_impl_blocks`, `iterate_trait_items`, `walk_local_defids_for_crate`) expose structured traversal over registries.
- Macro handling contains one notable semantic branch: `insert_macro_def` scans outer attributes, detects `#[rustc_builtin_macro]`, resolves the builtin transcriber through `MacroBuiltin`, and emits a diagnostic if the builtin name is unknown.
- Lang-item access is strict: `get_lang_item` and `get_lang_item_node` call `rust_fatal_error` when the requested item was never registered.

## Dependencies
- Includes `rust-hir-map.h`, `optional.h`, `rust-ast-full.h`, `rust-hir-full.h`, `rust-diagnostics.h`, `rust-item.h`, `rust-macro-builtins.h`, `rust-mapping-common.h`, and `rust-attribute-values.h`.
- Depends on AST/HIR node APIs for mappings and locations, diagnostic emitters, macro builtin registries, and canonical-path utilities.

## Integration points
- This is the main shared state nexus between parsing, name resolution, HIR lowering, trait/lang-item lookup, macro expansion, procedural macro loading, privacy analysis, and later semantic/codegen phases.
- Files in this same subset feed directly into it:
  - `rust-mapping-common.h` defines ID types.
  - `rust-canonical-path.h` provides path objects stored here.
  - `rust-lang-item.h` defines keys for lang-item maps.
  - `rust-attribute-values.h` contributes the builtin-macro attribute name.
- Because both AST and HIR objects are registered here, the class mediates transitions between frontend phases.

## Risks
- The singleton holds raw pointers to AST/HIR nodes released from `unique_ptr`s and never deleted here, relying on process-lifetime compiler ownership patterns. That is common in compilers but means ownership is subtle.
- The file is large and map-heavy; inconsistencies between insert paths can leave partial registrations that are difficult to diagnose.
- Several lookups return `tl::optional<T &>` or raw pointers into internal containers, so callers can hold references past expected mutation points.
- Many invariants are assertion-based rather than diagnostic-based, so malformed internal states may crash instead of producing recoverable compiler errors.
- `lookup_module_chidren_items` is misspelled in its API, which is harmless mechanically but suggests accumulated interface debt.

## Test/build signals
- The implementation is assertion-dense and uses `rust_fatal_error` for missing critical data such as lang items or exhausted IDs.
- Comments include FIXME notes, especially around lang-item error reporting and undocumented fields like `auto_traits`.
- There is no local selftest block; confidence depends on broad frontend integration tests because this registry sits on many hot paths.

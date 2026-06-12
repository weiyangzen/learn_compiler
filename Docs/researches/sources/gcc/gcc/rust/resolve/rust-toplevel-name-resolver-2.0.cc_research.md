# Research: sources/gcc/gcc/rust/resolve/rust-toplevel-name-resolver-2.0.cc

## Purpose
Implements the `Rust::Resolver2_0::TopLevel` AST visitor that collects crate-level definitions into name-resolution namespaces before later resolution passes run. It also flattens `use` trees into deferred import work items and records macro exports, enum variants, glob containers, and proc-macro imports coming from external crates.

## Important APIs/data structures
- `TopLevel::go(AST::Crate&)`: entry point for a pass over one crate.
- `TopLevel::insert_or_error_out(...)` and `insert_enum_variant_or_error_out(...)`: namespace insertion helpers that also capture node locations.
- `TopLevel::check_multiple_insertion_error(...)`: reports `E0428` duplicate-definition errors with `rich_location`.
- `TopLevel::visit_*` overrides for modules, items, enum variants, generics, macros, and `use` declarations.
- `TopLevel::ImportKind`: deferred import descriptor with `Kind::{Glob, Simple, Rebind}`, target `AST::SimplePath`, optional `AST::UseTreeRebind`, and destination ribs.
- `imports_to_resolve`: `unordered_map<NodeId, vector<ImportKind>>` consumed by later early-resolution logic.
- `node_locations`: `NodeId -> location_t` cache used to build multi-span duplicate-definition diagnostics.
- Helper functions `flatten`, `flatten_list`, `flatten_glob`, `flatten_rebind`, `prefix_subpaths`, and `prefix_rebinds` that linearize nested `use` syntax.

## Control flow
`TopLevel::go` visits the crate and then ensures the crate is registered as a glob container in `Analysis::Mappings`. Most `visit` methods insert the item name into a specific namespace, then delegate to `DefaultResolver::visit` to continue traversal.

Namespace behavior varies by item kind:
- Traits, enums, unions, type aliases, and trait item types go into `Namespace::Types`.
- Functions, statics, external statics, const generics, and most constants go into `Namespace::Values`.
- Tuple structs go into both type and value namespaces; unit structs only add a value binding after the type binding.
- Enum variants call `ctx.insert_variant`, optionally marking them as value-like depending on variant form.
- `maybe_insert_big_self` inserts `Self` for impl type contexts.

Macro handling is split:
- `#[macro_export] macro_rules!` entries are inserted only at crate root.
- `DeclMacro` items are inserted in the normal macro namespace.
- Macro definitions are also cached in `Analysis::Mappings`.
- `visit_extern_crate` pulls proc-macro definitions from `Analysis::Mappings`, inserts them into `ctx.macros`, and records them back into mapping tables as active defs before visiting the imported crate AST.

`visit(AST::UseDeclaration&)` flattens the use tree into simple paths, glob paths, and rebinding paths, captures the current value/type/macro ribs from `ctx`, and stores an `ImportKind` vector keyed by the use node id. The actual resolution is explicitly deferred to later passes.

## Dependencies
- Depends on `rust-toplevel-name-resolver-2.0.h` for the class declaration.
- Uses `DefaultResolver` and `NameResolutionContext` from resolver infrastructure.
- Consumes many AST node types from `rust-ast-full.h`.
- Uses `Analysis::Mappings` for glob-container registration, function tracking, and proc-macro lookup/registration.
- Uses `rust_error_at`, `ErrorCode::E0428`, `rich_location`, and `line_table` for diagnostics.
- Checks attribute spellings through `rust-attribute-values.h`.

## Integration points
- Feeds later resolver stages by populating namespace ribs and `imports_to_resolve`.
- Works in the fixed-point expansion flow from `Session::expansion`, which re-runs early name resolution and finishes with one extra `TopLevel` pass after desugaring.
- Bridges external crate metadata into local resolution by importing proc-macro definitions from mapping tables.
- Registers modules, crates, and enums as glob containers so glob imports can expand later.

## Risks
- Duplicate-definition tracking relies on `node_locations` being populated before all insertions; missing locations would degrade diagnostics.
- `visit_extern_crate` mixes mapping lookups, namespace inserts, and recursive crate visiting, so inconsistent imported metadata could produce partial macro visibility.
- Import flattening records ribs by reference; later consumers must respect those scope objects' lifetimes.
- `use foo::{self}` and module-import edge cases are called out by FIXME comments, indicating incomplete semantics.
- The pass is intentionally rerun in a fixed-point workflow; callers must tolerate repeated insertion attempts and the `dirty` flag semantics.

## Test/build signals
- No direct selftests appear in this file.
- Error paths are explicit and compiler-visible through `E0428` diagnostics.
- Comments state this pass is designed for repeated fixed-point execution, which is an implicit behavioral contract tested by expansion/name-resolution flows rather than local unit tests.

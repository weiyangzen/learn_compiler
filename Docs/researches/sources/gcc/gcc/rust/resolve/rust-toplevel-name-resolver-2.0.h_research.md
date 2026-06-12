# Research: sources/gcc/gcc/rust/resolve/rust-toplevel-name-resolver-2.0.h

## Purpose
Declares the `Rust::Resolver2_0::TopLevel` resolver pass, which scans a crate AST, inserts top-level definitions into the appropriate name-resolution namespaces, and records unresolved import work for later passes.

## Important APIs/data structures
- `class TopLevel : public DefaultResolver`: specialized AST visitor for top-level collection.
- `TopLevel(NameResolutionContext&)`: constructor binding the pass to a resolution context.
- `void go(AST::Crate&)`: public pass entry point.
- `bool is_dirty()`: reports whether new bindings were inserted during the pass.
- `ImportKind`: per-`use` descriptor carrying:
  - `Kind::{Glob, Simple, Rebind}`
  - `AST::SimplePath to_resolve`
  - optional `AST::UseTreeRebind rebind`
  - destination ribs for values/types/macros
  - `is_prelude` marker for prelude glob imports
- Factory helpers `ImportKind::Glob`, `Simple`, and `Rebind`.
- `get_imports_to_resolve()`: exposes the `NodeId -> vector<ImportKind>` table for downstream early resolution.
- Duplicate-check helpers `check_multiple_insertion_error`, `insert_or_error_out`, and `insert_enum_variant_or_error_out`.
- Private state:
  - `dirty`
  - `node_locations`
  - `node_forwarding`
  - `imports_to_resolve`

## Control flow
The header defines the pass shape rather than full behavior. Callers construct `TopLevel` with a shared `NameResolutionContext`, invoke `go`, and optionally inspect `is_dirty()` and `get_imports_to_resolve()`. The visitor overrides show which AST node categories the implementation handles directly: modules, traits, impl `Self`, trait item types, macro rules, functions, statics, structs, enum variants, enums, unions, constants, type aliases, extern crates, generic params, and `use` declarations.

The declared import workflow is explicit in comments: `TopLevel` lowers each `UseTree` into one or more `ImportKind` records, `Early` resolves them, and a later finalize step inserts the resulting bindings into persistent ribs/stacks.

## Dependencies
- Includes resolver and AST interfaces: `rust-ast-visitor.h`, `rust-ast.h`, `rust-item.h`, `rust-name-resolution-context.h`, `rust-default-resolver.h`.
- Uses `tl::optional`, `unordered_map`, `vector`, `NodeId`, `Identifier`, `Namespace`, and `Rib`.
- The specialization of `std::less<ImportKind>` depends on `AST::SimplePath::as_string()` and `Kind` ordering.

## Integration points
- Serves as the interface consumed by expansion and name-resolution orchestration in session management.
- Shares a mutable `NameResolutionContext` with other resolver passes.
- Exposes deferred import data to the early resolver/finalization pipeline.
- Uses `DefaultResolver` virtual hooks to interpose only where top-level collection differs from default traversal.

## Risks
- `node_forwarding` is declared but not documented here, so its ownership/use expectations are unclear from the interface.
- `ImportKind` stores rib references; misuse after scope teardown would be invalid.
- The custom `std::less<ImportKind>` compares both path string and kind, but uses `&&` rather than a lexicographic fallback, which is unusual and could make ordered containers behave unexpectedly if used heavily.
- The public API exposes mutable access to `imports_to_resolve`, so downstream code can mutate resolver output without guardrails.

## Test/build signals
- Strong inline comments describe the intended multi-pass import pipeline, providing a clear contract for integration tests.
- No local test hooks or selftests are declared in the header.

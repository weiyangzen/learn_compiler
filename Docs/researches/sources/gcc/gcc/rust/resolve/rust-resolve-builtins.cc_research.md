# Research: sources/gcc/gcc/rust/resolve/rust-resolve-builtins.cc

## Purpose
This file seeds builtin Rust types into resolver and type-checker state. It assigns synthetic node IDs for language-prelude types and then creates corresponding `TyTy` builtin type objects.

## Important APIs/Data Structures
- X-macro table `BUILTIN_TYPES` describing builtin scalar and special types.
- `builtin_count`, `builtin_names[]`, and static `builtin_node_ids[]` generated from that table.
- `setup_lang_prelude(NameResolutionContext&)`: inserts builtin names into a prelude rib.
- `setup_type_ctx()`: creates HIR IDs and `TyTy::BaseType` instances, then registers them with `Resolver::TypeCheckContext`.

## Control Flow
`setup_lang_prelude(...)` enters a `Rib::Kind::Prelude` scope, allocates a fresh node ID for each builtin name, inserts it into `ctx.types`, and stores the IDs in the static array. Later `setup_type_ctx()` allocates matching HIR IDs, instantiates concrete `TyTy` objects from the same macro table, inserts node-to-HIR mappings, and registers the builtin types with the type-checker context. Unit type is handled separately at the end.

## Dependencies
The implementation depends on `NameResolutionContext`, `Analysis::Mappings`, `TyTy` builtin type classes, and `Resolver::TypeCheckContext`.

## Integration Points
The new resolver uses `setup_lang_prelude(...)` to make builtin type names resolvable, while the late resolver calls `setup_type_ctx()` before resolving the crate so later type-checking code can find builtin types by node and HIR IDs.

## Risks
Initialization order matters: `setup_type_ctx()` assumes `builtin_node_ids[]` has already been populated by `setup_lang_prelude(...)`. The file also allocates `TyTy` objects with `new` and relies on global type-context ownership rather than local lifetime management.

## Test/Build Signals
The file uses `rust_assert` during builtin insertion but has no dedicated self-tests. The X-macro approach keeps the resolver and type-context tables aligned at compile time, which is a useful maintenance signal.

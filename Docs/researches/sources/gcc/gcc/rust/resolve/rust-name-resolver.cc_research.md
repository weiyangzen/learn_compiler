# Research: sources/gcc/gcc/rust/resolve/rust-name-resolver.cc

## Purpose
This file implements the legacy resolver storage classes in `Rust::Resolver`: ribs keyed by canonical paths, stacks of ribs, and a singleton `Resolver` shell.

## Important APIs/Data Structures
- `Resolver::Rib`: stores `path_mappings`, reverse mappings, declaration loci, per-definition references, and declaration item types.
- `Scope`: manages a `std::vector<Rib*>` stack and provides `insert`, `lookup`, `lookup_decl_type`, `lookup_rib_for_decl`, `push`, `pop`, and `append_reference_for_def`.
- `Resolver` singleton scaffolding through `Resolver::get()`.

## Control Flow
Names are inserted into the current rib with duplicate detection via a callback. Lookups reverse-iterate the scope stack from innermost to outermost rib until a canonical path is found. References are attached to the rib that originally declared the target definition. The singleton `Resolver` is lazily allocated, but its resolved-name/type/misc APIs are placeholders.

## Dependencies
The file depends on the legacy header, AST full definitions, and `options.h` for the feature flag separating resolver versions.

## Integration Points
This is the storage backend for the old `rust-ast-resolve.h` facade and older canonical-path based resolution. It coexists with the newer `Resolver2_0` code, mainly as compatibility or migration scaffolding.

## Risks
All `Resolver::insert_resolved_*` and `lookup_resolved_*` functions are `rust_unreachable()`, so the singleton backend is intentionally incomplete. `Scope::push()` heap-allocates ribs and `pop()` returns raw pointers without deleting them here, so ownership is external and easy to misuse. The coexistence with resolver 2.0 increases the chance of stale code paths.

## Test/Build Signals
The file has basic assertions but no local tests. The many `rust_unreachable()` stubs are a strong signal that only parts of this legacy implementation are expected to be live in current builds.
